## `sources/bpf-next/sound/synth/emux/soundfont.c`
- Purpose: generic ALSA soundfont loader/search layer for synth drivers, handling OSS-compatible patch formats, sample metadata/data ingestion, preset rebuilds, and GUS patch translation.
- Important symbols: `snd_soundfont_load()` dispatches patch opcodes; `open_patch()/close_patch()` gate one active client via `open_client`; `newsf()`, `sf_zone_new()`, `sf_sample_new()` build linked font/zone/sample state; `rebuild_presets()` and `snd_soundfont_search_zone()` maintain/query the preset index; exported helpers include `snd_sf_linear_to_log()`, `snd_sf_calc_parm_hold()`, `snd_sf_calc_parm_attack()`, `snd_sf_calc_parm_decay()`, `snd_sf_new()`, `snd_sf_free()`, and removal APIs.
- Dependencies/config: uses `copy_from_user()`, ALSA soundfont structs/constants from `<sound/soundfont.h>`, OSS legacy patch formats from `<sound/seq_oss_legacy.h>`, and driver callbacks in `sflist->callback` for sample allocation/free/reset against `snd_util_memhdr`.
- Integration role: sits between userspace patch upload tools and hardware-specific synth drivers; drivers provide memory/sample callbacks while this file owns logical font organization and preset aliasing.
- Risks: `load_info()` can create zones with `sample == NULL` until a later rebuild; alias recursion in `search_zones()` is capped at depth 5 but malformed mappings still suppress output; `snd_soundfont_remove_unlocked()` assumes locked entries stay at list tail/head order via monotonic counters; preset deletion logic is pointer-list sensitive.
- Study notes: pay attention to “shared” vs “locked” font semantics, rebasing in `load_data()`, and how `set_sample()` mutates voice offsets in place by adding sample base offsets.

## `sources/bpf-next/sound/synth/util_mem.c`
- Purpose: tiny generic allocator for soundcard-local memory, tracking allocated blocks by offset inside a fixed-size address space.
- Important symbols: `snd_util_memhdr_new()/free()` manage allocator lifetime; `snd_util_mem_alloc()/free()` are mutex-wrapped public APIs; `__snd_util_mem_alloc()`, `__snd_util_memblk_new()`, `__snd_util_mem_free()` are unlocked internals; `snd_util_mem_avail()` reports remaining capacity.
- Dependencies/config: relies on Linux list API, mutexes, and ALSA `snd_util_memhdr` / `snd_util_memblk` definitions from `<sound/util_mem.h>`.
- Integration role: backing allocator for subsystems like the soundfont loader that need device-memory offsets rather than pageable kernel memory.
- Risks: first-fit allocator with no compaction can fragment; `__snd_util_mem_alloc()` depends on block list staying sorted by offset because new blocks are inserted adjacent to `prev`; sizes are rounded to even bytes only.
- Study notes: `hdr->block_extra_size` lets callers extend block records, so users may cast beyond base `snd_util_memblk`.

## `sources/bpf-next/sound/usb/6fire/Makefile`
- Purpose: builds the TerraTec 6Fire USB module from `chip.o`, `comm.o`, `midi.o`, `control.o`, `firmware.o`, and `pcm.o`.
- Important symbols/config: `snd-usb-6fire-y += ...`; `obj-$(CONFIG_SND_USB_6FIRE) += snd-usb-6fire.o`.
- Dependencies/config: gated by `CONFIG_SND_USB_6FIRE`.
- Integration role: subdirectory build glue consumed by top-level `sound/usb/Makefile`.
- Risks: object ordering matters if there are hidden init/exit symbol dependencies, though none are visible here.
- Study notes: this driver is standalone, not layered on `snd-usb-audio`.

## `sources/bpf-next/sound/usb/6fire/chip.c`
- Purpose: module entrypoint and device lifecycle for the 6Fire driver, coordinating firmware load, ALSA card creation, and child runtime initialization.
- Important symbols: module params `index[]`, `id[]`, `enable[]`; `usb6fire_chip_probe()` handles multi-interface deduplication plus staged init `fw -> comm -> midi -> pcm -> control -> snd_card_register`; `usb6fire_chip_disconnect()` tears down after last interface; `usb6fire_chip_abort()` and `usb6fire_card_free()` delegate to subsystems.
- Dependencies/config: depends on local runtime modules plus USB/ALSA core; uses `register_mutex` and shared `chips[]` registry to merge interfaces.
- Integration role: central owner of `struct sfire_chip`, exposing it as `card->private_data` and as `usb_set_intfdata()`.
- Risks: `enable[]` is declared but not consulted in probe; init ordering is strict because later subsystems assume earlier ones exist; disconnect relies on `intf_count` correctness across multiple interfaces.
- Study notes: firmware cold-start path returns `0` after upload without creating a card, so re-enumeration/probe is expected.

## `sources/bpf-next/sound/usb/6fire/chip.h`
- Purpose: shared top-level runtime definition for the 6Fire driver.
- Important symbols: `struct sfire_chip` holds `usb_device`, `snd_card`, interface reference count, shutdown flag, and child runtimes `midi`, `pcm`, `control`, `comm`.
- Dependencies/config: includes `common.h` forward declarations.
- Integration role: common state passed across all 6Fire submodules.
- Risks: no locking primitives in the struct; concurrency is managed externally per subsystem.
- Study notes: `shutdown` is the key global stop flag checked by URB handlers.

## `sources/bpf-next/sound/usb/6fire/comm.c`
- Purpose: low-level control/event transport for endpoint 1, including command packet formatting and async receive handling for MIDI-in messages.
- Important symbols: `usb6fire_comm_init_urb()` standardizes outbound interrupt URBs; `usb6fire_comm_receiver_handler()` resubmits the receive URB and forwards `0x10` packets to MIDI; `usb6fire_comm_init_buffer()` encodes device-specific request formats; `write8/write16` allocate short temporary buffers and send via `usb_interrupt_msg()`.
- Dependencies/config: depends on `struct comm_runtime`, `sfire_chip`, and optional `midi_runtime`; uses interrupt endpoint 1 for both send and receive.
- Integration role: foundational service used by `control.c` and `midi.c` for register writes and MIDI event ingress.
- Risks: receive handler silently ignores unknown packet types; dynamic allocation on every `write8/write16` is simple but not cheap; `COMM_FPGA_EP` is defined but unused here.
- Study notes: buffer format varies by request opcode (`0x02`, `0x12`, `0x20`-`0x22`), so protocol reverse-engineering lives here.

## `sources/bpf-next/sound/usb/6fire/comm.h`
- Purpose: communication runtime declaration for the 6Fire control path.
- Important symbols: `COMM_RECEIVER_BUFSIZE = 64`; `struct comm_runtime` contains chip pointer, embedded receive URB, receive buffer, serial byte, and function pointers `init_urb`, `write8`, `write16`.
- Dependencies/config: includes `common.h`.
- Integration role: abstraction boundary so MIDI/control code can use comm services without knowing packet setup details.
- Risks: `write16` prototype names parameters `vh, vl`, while implementation uses `vl, vh`; call sites must match position, not name.
- Study notes: embedded URB storage avoids separate URB allocation for the receiver.

## `sources/bpf-next/sound/usb/6fire/common.h`
- Purpose: shared minimal include/forward-declaration header for the 6Fire driver.
- Important symbols: `PREFIX "6fire: "` and forward declarations for runtime structs.
- Dependencies/config: includes `linux/usb.h`, `linux/slab.h`, and `sound/core.h`.
- Integration role: prevents include cycles among submodules.
- Risks: `PREFIX` is defined but much of the driver logs directly without it.
- Study notes: intentionally small; most subsystem-specific contracts live elsewhere.

## `sources/bpf-next/sound/usb/6fire/control.c`
- Purpose: ALSA mixer/control implementation plus device register initialization for routing, gain, mute, rate, channel enablement, and “digital thru”.
- Important symbols: `init_data[]` is the hardware bootstrap register script; `usb6fire_control_*_update()` mirror runtime state to device registers; `usb6fire_control_set_rate()` changes USB altsetting and device clock; `vol_elements`, `mute_elements`, `elements` define ALSA controls; `usb6fire_control_add_virtual()` builds virtual master/follower groups.
- Dependencies/config: depends on `comm` write helpers and `chip->card`; uses ALSA control/TLV APIs and constants from `control.h`.
- Integration role: exposes user-facing mixer controls and offers rate/channel programming services used by PCM.
- Risks: most comm writes ignore return values during init/update; runtime fields are zero-initialized, so early updates send implicit defaults; cleanup on partial control registration failure only frees `rt`, not already-added ALSA controls.
- Study notes: output volume is inverted on-device (`180 - value`), input gain is centered around 15 in userspace but stored as signed offsets.

## `sources/bpf-next/sound/usb/6fire/control.h`
- Purpose: control runtime declarations and samplerate enums for the 6Fire driver.
- Important symbols: `CONTROL_RATE_*` enum ordering matches packet size/rate arrays in other files; `struct control_runtime` stores callbacks for streaming/rate/channel changes plus switch and gain state bitfields.
- Dependencies/config: includes `common.h`.
- Integration role: state bridge between ALSA controls and PCM/comm logic.
- Risks: `element[CONTROL_MAX_ELEMENTS]` exists but is unused in visible code.
- Study notes: `usb_streaming` and `digital_thru_switch` jointly influence hardware streaming state.

## `sources/bpf-next/sound/usb/6fire/firmware.c`
- Purpose: firmware loader for the 6Fire device, including Intel HEX parsing for EZ-USB firmware and bit-reversed FPGA bulk upload.
- Important symbols: `MODULE_FIRMWARE(...)` declares three firmware blobs; `usb6fire_fw_ihex_*` parse/validate ihex records; `usb6fire_fw_ezusb_upload()` stops CPU, writes records, optional postdata, then resumes CPU; `usb6fire_fw_fpga_upload()` streams bit-reversed FPGA data; `usb6fire_fw_init()` reads device state and runs the correct stage.
- Dependencies/config: uses firmware API, control/bulk USB transfers, `bitrev8`, and a hardcoded `known_fw_versions` whitelist.
- Integration role: mandatory pre-ALSA bring-up step in `chip_probe()`.
- Risks: only type-00/type-01 ihex records are accepted; any other ihex record type hard-fails; version matching checks only two bytes; hardcoded endpoint max packet payload array must stay in sync with PCM definitions.
- Study notes: state machine is explicit: `0x01` means loader firmware missing, `0x02` means FPGA/app firmware missing, `0x03` means runtime firmware active.

## `sources/bpf-next/sound/usb/6fire/firmware.h`
- Purpose: firmware state constants and init prototype for 6Fire.
- Important symbols: `FW_READY`, `FW_NOT_READY`, `usb6fire_fw_init()`.
- Dependencies/config: includes `common.h`.
- Integration role: used by probe logic to distinguish “ready now” vs “firmware uploaded, wait for re-enumeration”.
- Risks: enum values are simple and driver-specific, not generic USB audio states.
- Study notes: probe treats `FW_NOT_READY` as success without card registration.

## `sources/bpf-next/sound/usb/6fire/midi.c`
- Purpose: rawmidi implementation for the 6Fire device over the comm endpoint.
- Important symbols: `usb6fire_midi_out_trigger()` primes transmit URBs from ALSA rawmidi; `usb6fire_midi_out_handler()` continues draining queued output; `usb6fire_midi_in_received()` is the callback invoked by `comm.c`; `snd_rawmidi_new()` creates one duplex port.
- Dependencies/config: depends on `comm_runtime->init_urb()` for out URB setup and on `comm` receive path for input delivery.
- Integration role: provides ALSA MIDI endpoints and binds device protocol to ALSA rawmidi semantics.
- Risks: `midi_out_drain()` busy-waits with sleeps up to ~1s; `rt->out` is used as transmit-active flag, so concurrent trigger/close paths depend on spinlock discipline; no explicit port multiplexing support.
- Study notes: transmit packets reserve the first four bytes for device framing (`0x80`, size, zero, serial).

## `sources/bpf-next/sound/usb/6fire/midi.h`
- Purpose: MIDI runtime declaration for the 6Fire driver.
- Important symbols: `struct midi_runtime` with ALSA instance, current in/out substreams, locks, outbound URB/buffer, serial counter, and `in_received` callback.
- Dependencies/config: includes `common.h`.
- Integration role: shared state between `midi.c`, `comm.c`, and chip teardown.
- Risks: fields `in_active` and `buffer_offset` are present but unused in visible code.
- Study notes: outbound URB is embedded, mirroring the comm receiver pattern.

## `sources/bpf-next/sound/usb/6fire/pcm.c`
- Purpose: ALSA PCM engine for 6Fire, implementing synchronized isochronous capture/playback, stream start/stop, sample-rate programming, and ALSA buffer movement.
- Important symbols: rate tables must align with `control.h`/`firmware.c`; `usb6fire_pcm_set_rate()` programs hardware via control callbacks; `usb6fire_pcm_stream_start()/stop()` manage URB lifecycles; `usb6fire_pcm_capture()` and `usb6fire_pcm_playback()` translate between device packets and ALSA DMA buffers; URB handlers couple input completion to output packet construction.
- Dependencies/config: depends on `control_runtime` for stream/rate/channel commands, USB isochronous URBs, ALSA PCM ops, and constants from `pcm.h`.
- Integration role: audio data plane for the standalone 6Fire driver.
- Risks: URB submit return values in handlers are mostly ignored; packet/sample-format pointer arithmetic is subtle (`urb->buffer - 1` for S32 paths); stream startup waits only for first outbound completion and converts timeout to `-EIO`; panic state permanently disables future PCM until reconnect.
- Study notes: device packet headers are regenerated per isopacket with `0xaa 0xaa frame_count 0x00`, and each sample’s 4th byte is forced to `0x40`.

## `sources/bpf-next/sound/usb/6fire/pcm.h`
- Purpose: PCM constants and runtime structs for 6Fire.
- Important symbols: `PCM_N_URBS = 16`, `PCM_N_PACKETS_PER_URB = 8`, `PCM_MAX_PACKET_SIZE = 604`; `struct pcm_urb` embeds `struct urb` plus packet descriptors contiguously; `struct pcm_substream` tracks DMA and period offsets; `struct pcm_runtime` owns stream state, URBs, packet sizes, waitqueue, and mutex.
- Dependencies/config: includes ALSA PCM and mutex headers plus `common.h`.
- Integration role: shared layout used by PCM init, handlers, and teardown.
- Risks: comments note sync requirements with other files; any drift breaks firmware/control assumptions.
- Study notes: `rate` stores an index into local tables, not a Hertz value.

## `sources/bpf-next/sound/usb/Kconfig`
- Purpose: Kconfig menu for ALSA USB drivers, including generic USB audio and several specialized device drivers.
- Important symbols/config: `menuconfig SND_USB`; `config SND_USB_6FIRE` selects `FW_LOADER`, `BITREVERSE`, `SND_RAWMIDI`, `SND_PCM`, `SND_VMASTER`; `config SND_BCD2000` selects `SND_RAWMIDI`; `config SND_USB_CAIAQ` selects `SND_HWDEP`, `SND_RAWMIDI`, `SND_PCM`; `SND_USB_CAIAQ_INPUT` optionally adds input-device support.
- Dependencies/config: visible dependencies include `USB`, architecture guards for some drivers, and optional media-controller/QMI links for others.
- Integration role: build-time feature switches consumed by the Makefiles in this subset.
- Risks: `SND_USB_6FIRE` help text still points to an external firmware install site; specialized drivers live alongside the generic `snd-usb-audio` stack, so config overlap can affect device binding.
- Study notes: 6Fire is explicitly not handled by the generic USB audio driver in this subset.

## `sources/bpf-next/sound/usb/Makefile`
- Purpose: top-level build glue for ALSA USB support.
- Important symbols/config: builds `snd-usb-audio` from many core objects, conditionally adds `midi2.o` and `media.o`, builds shared `snd-usbmidi-lib.o`, and descends into `misc/ usx2y/ caiaq/ 6fire/ hiface/ bcd2000/ qcom/`.
- Dependencies/config: driven by `CONFIG_SND_USB_*` symbols from Kconfig.
- Integration role: connects generic and specialized USB audio subdrivers into the overall sound build.
- Risks: specialized subdirs are gated by `CONFIG_SND`, not their own symbol at descent level; actual object emission still happens inside subdir Makefiles.
- Study notes: `snd-usbmidi-lib.o` is a shared helper for multiple USB drivers, unlike 6Fire/caiaq custom MIDI stacks.

## `sources/bpf-next/sound/usb/bcd2000/Makefile`
- Purpose: build file for the Behringer BCD2000 driver.
- Important symbols/config: `snd-bcd2000-y := bcd2000.o`; `obj-$(CONFIG_SND_BCD2000) += snd-bcd2000.o`.
- Dependencies/config: tied to `CONFIG_SND_BCD2000`.
- Integration role: subdir build hook from `sound/usb/Makefile`.
- Risks: single-object module means all functionality and teardown live in one file.
- Study notes: this is MIDI-only in visible code.

## `sources/bpf-next/sound/usb/bcd2000/bcd2000.c`
- Purpose: standalone USB rawmidi driver for the Behringer BCD2000 DJ controller, including device init sequence and interrupt URB I/O.
- Important symbols: `id_table` matches vendor/product `0x1397:0x00bd`; `bcd2000_init_sequence[]` is a 52-byte startup command; `bcd2000_midi_handle_input()` interprets first byte as payload length; `bcd2000_midi_send()` frames outbound packets with `device_cmd_prefix`; `bcd2000_probe()/disconnect()` manage ALSA card and URBs.
- Dependencies/config: uses ALSA rawmidi, USB interrupt URBs on endpoints `0x81` and `0x01`, bitmap-tracked card slots, and a mutex for global device indexing.
- Integration role: specialized controller driver outside `snd-usb-audio`.
- Risks: `midi_out_active` and substream pointers are unsynchronized; error paths after URB allocation can leak partially allocated URBs until card free; initialization completion waits on an anchor timeout rather than explicit device ack.
- Study notes: driver treats device packets as `[payload_len][payload...]` on input and `[0x03,0x00,len,payload...]` on output.

## `sources/bpf-next/sound/usb/caiaq/Makefile`
- Purpose: build file for Native Instruments/caiaq devices.
- Important symbols/config: `snd-usb-caiaq-y := device.o audio.o midi.o control.o`; `snd-usb-caiaq-$(CONFIG_SND_USB_CAIAQ_INPUT) += input.o`; `obj-$(CONFIG_SND_USB_CAIAQ) += snd-usb-caiaq.o`.
- Dependencies/config: optional input layer is separately gated.
- Integration role: assembles the caiaq multi-function driver.
- Risks: conditional input object means code must compile cleanly both with and without input support.
- Study notes: unlike 6Fire, caiaq has its own internal EP1 command protocol and optional Linux input integration.

## `sources/bpf-next/sound/usb/caiaq/audio.c`
- Purpose: PCM streaming implementation for caiaq devices, including URB allocation, device-specific payload packing/unpacking for multiple alignment modes, and shared streaming across multiple logical substreams.
- Important symbols: `snd_usb_caiaq_pcm_hardware`; `stream_start()/stream_stop()` drive inbound URBs and paired outbound echo; `snd_usb_caiaq_pcm_prepare()` sets audio params via EP1 command path and freezes supported rate to the first active client; `read_in_urb_mode0/2/3()` and `fill_out_urb_mode_0/3()` handle protocol variants; `alloc_urbs()/free_urbs()` allocate isoch URB arrays.
- Dependencies/config: depends on `snd_usb_caiaq_set_audio_params()` from `device.c`, device spec fields like `data_alignment`, and the shared `snd_usb_caiaqdev`.
- Integration role: audio data plane for the caiaq driver, registered by `setup_card()`.
- Risks: protocol handling is heavily device-format-specific; `alloc_urbs()` early-return paths can leave previously allocated URBs for caller cleanup; streaming state is shared across all substreams, so first opener constrains rate for others until all close.
- Study notes: mode 2/3 include integrity/check bytes and set `input_panic`/`output_panic` on mismatches, which then surface as XRUN positions.

## `sources/bpf-next/sound/usb/caiaq/audio.h`
- Purpose: audio subsystem API declarations for caiaq.
- Important symbols: `snd_usb_caiaq_audio_init()`, `snd_usb_caiaq_audio_disconnect()`, `snd_usb_caiaq_audio_free()`.
- Dependencies/config: relies on `struct snd_usb_caiaqdev` from `device.h`.
- Integration role: keeps `device.c` decoupled from audio implementation details.
- Risks: none visible beyond normal ownership expectations.
- Study notes: clear separation between disconnect-time stop and final free.

## `sources/bpf-next/sound/usb/caiaq/control.c`
- Purpose: exposes device-specific LED/IO controls as ALSA controls for many Native Instruments products.
- Important symbols: generic handlers `control_info/get/put`; `CNT_INTVAL` marks byte-valued controls vs packed boolean bits; large controller descriptor tables (`*_controller[]`) map human-readable control names to indices; `add_controls()` instantiates controls from the chosen table.
- Dependencies/config: depends on EP1 command helpers in `device.c`, product IDs from `device.h`, and ALSA control APIs.
- Integration role: optional user-facing hardware control layer added after card registration.
- Risks: `control_put()` mutates `control_state` optimistically and rolls back on send failure, but concurrent updates are not locked; product-specific command path branching is extensive and easy to desynchronize from firmware expectations.
- Study notes: some devices use `EP1_CMD_DIMM_LEDS`, some `WRITE_IO`, and Traktor Kontrol S4 bypasses EP1 entirely for intensity writes via bulk EP8.

## `sources/bpf-next/sound/usb/caiaq/control.h`
- Purpose: control subsystem init prototype for caiaq.
- Important symbols: `snd_usb_caiaq_control_init()`.
- Dependencies/config: relies on `struct snd_usb_caiaqdev`.
- Integration role: simple interface boundary from `device.c`.
- Risks: none visible.
- Study notes: all control specialization is data-driven from the big tables in `control.c`.

## `sources/bpf-next/sound/usb/caiaq/device.c`
- Purpose: central device/card lifecycle for the caiaq driver, owning EP1 command handling, capability discovery, startup quirks, and subsystem initialization.
- Important symbols: `snd_usb_id_table[]` enumerates supported products; `usb_ep1_command_reply_dispatch()` demuxes async EP1 replies into spec/audio-param/MIDI/input/control paths; `snd_usb_caiaq_send_command*()` and `snd_usb_caiaq_set_audio_params()` define the EP1 command protocol; `setup_card()` applies product quirks then initializes audio/MIDI/input/control; `create_card()/init_card()/snd_probe()/snd_disconnect()` manage ALSA card and URBs.
- Dependencies/config: depends on ALSA core, USB bulk URBs, submodules `audio`, `midi`, `control`, optional `input`, and `snd_usb_audio` base struct from `../usbaudio.h`.
- Integration role: main coordinator and state owner for all caiaq device functions.
- Risks: command protocol is synchronous only by waitqueues and shared reply state (`spec_received`, `audio_parm_answer`); failure after `snd_card_register()` but before control init can leave partially visible devices; uses interface altsetting `0 -> 1` unconditionally.
- Study notes: card registration happens before control creation, unlike 6Fire; EP1 is both control command transport and async event/midi reply channel.

## `sources/bpf-next/sound/usb/caiaq/device.h`
- Purpose: shared constants, protocol IDs, device spec, and master runtime struct for caiaq devices.
- Important symbols: USB product IDs; EP1 command opcodes (`GET_DEVICE_INFO`, `READ_IO`, `MIDI_WRITE`, `AUDIO_PARAMS`, etc.); `struct caiaq_device_spec`; `struct snd_usb_caiaqdev` with embedded `snd_usb_audio`, URBs, buffers, waitqueues, stream/input/control/rawmidi state; helper macros `caiaqdev()` and `caiaqdev_to_dev()`.
- Dependencies/config: includes generic USB audio header `../usbaudio.h`.
- Integration role: canonical shared contract across caiaq submodules.
- Risks: many subsystems share mutable fields in one struct with minimal fine-grained locking; prototype typo `bbp` in `snd_usb_caiaq_set_audio_params()` does not match implementation naming but not ABI.
- Study notes: `control_state[256]` acts as a generalized device-side LED/IO shadow buffer.

## `sources/bpf-next/sound/usb/caiaq/input.c`
- Purpose: optional Linux input-device layer for caiaq controllers, translating device IO/ERP/analog reports into key and absolute events.
- Important symbols: large product-specific keycode tables; `decode_erp()` converts dual-phase endless rotary readings into 0..999 positions; `snd_caiaq_input_read_*()` parse EP1 or EP4 payloads; `snd_usb_caiaq_ep4_reply_dispatch()` handles bulk endpoint 4 for newer controllers; `snd_usb_caiaq_input_init()` configures capabilities per product and may allocate `ep4_in_urb`.
- Dependencies/config: compiled only with `CONFIG_SND_USB_CAIAQ_INPUT`; depends on Linux input subsystem, product IDs, EP1 auto-message settings, and optional EP4 bulk traffic.
- Integration role: extra HID-like surface layered on top of the same audio device for controller products.
- Risks: product-specific parsing is dense and brittle; some `absbit` manipulation for MASCHINE pads uses direct bit arithmetic that merits scrutiny; dispatch paths assume minimum message sizes and otherwise silently requeue.
- Study notes: older devices receive input via EP1 auto-messages, while X1/S4/Maschine use EP4 bulk input for richer state.

## `sources/bpf-next/sound/usb/caiaq/input.h`
- Purpose: optional input subsystem API for caiaq.
- Important symbols: dispatch/init/disconnect/free prototypes.
- Dependencies/config: used only when input support is enabled.
- Integration role: keeps `device.c` and EP1 callback code conditionally connected to input support.
- Risks: none visible.
- Study notes: `dispatch()` is fed from EP1 reply handling, while `disconnect/free` manage EP4 resources.

## `sources/bpf-next/sound/usb/caiaq/midi.c`
- Purpose: rawmidi support for caiaq devices over the EP1 command channel.
- Important symbols: trigger handlers register active input/output substreams; `snd_usb_caiaq_midi_send()` frames output as `EP1_CMD_MIDI_WRITE`, port `0`, length, payload; `snd_usb_caiaq_midi_handle_input()` feeds ALSA from EP1 replies; `snd_usb_caiaq_midi_output_done()` continues queued transmission.
- Dependencies/config: depends on shared `snd_usb_caiaqdev`, EP1 bulk out URB embedded in `device.c`, and device spec counts for port creation.
- Integration role: MIDI subsystem initialized conditionally based on `spec.num_midi_in/out`.
- Risks: active substream pointers and `midi_out_active` are not visibly locked; only port 0 is used in output framing even though multiple MIDI ports are possible in `snd_rawmidi_new()`.
- Study notes: send path reuses the single shared `midi_out_urb` allocated in `init_card()`.

## `sources/bpf-next/sound/usb/caiaq/midi.h`
- Purpose: caiaq MIDI subsystem declarations.
- Important symbols: `snd_usb_caiaq_midi_init()`, `snd_usb_caiaq_midi_handle_input()`, `snd_usb_caiaq_midi_output_done()`.
- Dependencies/config: relies on `struct snd_usb_caiaqdev`.
- Integration role: public entrypoints from `device.c` and EP1 callbacks.
- Risks: none visible.
- Study notes: output completion callback is wired during card init, not MIDI init.

## `sources/bpf-next/sound/usb/card.c`
- Purpose: core ALSA `snd-usb-audio` driver entrypoint, handling card creation, interface aggregation, stream/mixer/MIDI discovery, power management, quirk application, and registration.
- Important symbols: many module params (`index`, `id`, `enable`, `vid`, `pid`, `device_setup`, `ignore_ctl_error`, `autoclock`, `lowlatency`, `quirk_alias`, `delayed_register`, `implicit_fb`, `quirk_flags`, `use_vmalloc`, `skip_validation`); platform hook APIs `snd_usb_register_platform_ops()`, `snd_usb_unregister_platform_ops()`, `snd_usb_rediscover_devices()`; core probe path `usb_audio_probe()`; helpers `snd_usb_audio_create()`, `snd_usb_create_streams()`, `snd_usb_create_stream()`, `try_to_register_card()`; lifecycle/power functions `usb_audio_disconnect()`, `snd_usb_lock_shutdown()`, `snd_usb_autoresume()`, suspend/resume handlers.
- Dependencies/config: integrates many local generic USB audio modules (`mixer`, `endpoint`, `stream`, `quirks`, `midi`, `midi2`, `media`, etc.) plus USB core and ALSA.
- Integration role: generic USB audio stack used for UAC devices; distinct from specialized subdrivers like 6Fire, BCD2000, and caiaq in this subset.
- Risks: complex multi-interface aggregation depends on `register_mutex`, `active`, `usage_count`, and `shutdown` atomics staying consistent; delayed/quirk-based registration paths are subtle; platform callbacks are singleton global state.
- Study notes: this file is the best entry for generic driver architecture: interface matching, quirk aliasing, stream discovery from UAC descriptors, and runtime PM/shutdown coordination all converge here.
