## `sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf_core.c`
- Purpose: core setup/power-management code for the PDAudioCF PCMCIA capture device and its AK4117 S/PDIF receiver.
- Important symbols: `pdacf_ak4117_read/write()` implement serialized register access over FPGA registers; `pdacf_reset()` sequences `PDAUDIOCF_PDN`/`PDAUDIOCF_RST`; `snd_pdacf_ak4117_create()` programs AK4117 defaults and matching FPGA bits; `snd_pdacf_suspend()/resume()` manage ALSA power state and link re-lock.
- Dependencies: ALSA core/info APIs, `snd_ak4117_*` helpers, low-level `pdacf_reg_read/write()` and register/bit definitions from `pdaudiocf.h`.
- Integration role: creates `struct snd_pdacf`, exposes a proc entry, initializes AK4117 callbacks, caches suspend state in `suspend_reg_scr`, and restores FPGA registers on resume via `pdacf_reinit()`.
- Risks: AK4117 access is polling-based with fixed 1000-iteration `udelay(5)` loops; timeout paths log and bail but return `0` on read failure. Direct `inw/outw` is mixed with cached `regmap` writes, so cache/hardware divergence is an intentional concern around suspend/powerdown.
- Study notes: the LED state reflects AK4117 lock via `snd_pdacf_ak4117_change()`. Interrupt enable and transport config are restored from `chip->regmap`, so other files that mutate `IER`/`TCR` affect resume behavior.

## `sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf_irq.c`
- Purpose: top-half/bottom-half IRQ handling plus PCM data extraction from the card SRAM/FIFO into the ALSA capture buffer.
- Important symbols: `pdacf_interrupt()` filters stale/config/suspend states, checks `ISR`, reports overruns, optionally wakes the threaded handler, and triggers `snd_ak4117_check_rate_and_errors()`. `pdacf_threaded_irq()` drains data, updates ring pointers, and calls `snd_pcm_period_elapsed()`.
- Dependencies: raw port I/O (`inw`), AK4117 rate/error handling, ALSA PCM runtime state, and `struct snd_pdacf` format fields filled by PCM prepare.
- Integration role: this is the runtime data path for capture; `pdacf_transfer()` dispatches to format-specific helpers using `pcm_sample`, `pcm_frame`, `pcm_channels`, `pcm_swab`, `pcm_little`, and `pcm_xor`.
- Risks: transfer logic depends on many precomputed format fields being coherent. Size estimation from `WDP-RDP` and the `if (size > 64) size -= 32;` heuristic is hardware-specific and non-obvious. The top half returns `IRQ_HANDLED` even for ignored states, which may mask shared-IRQ diagnostics.
- Study notes: 24-bit packed formats have dedicated byte emitters; 16/32-bit paths operate on `u16`/`u32` views directly. Mono paths discard extra reads to match device framing.

## `sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf_pcm.c`
- Purpose: ALSA PCM capture interface for PDAudioCF, including SRAM draining, hardware-format programming, and trigger logic.
- Important symbols: `pdacf_pcm_clear_sram()` empties device SRAM until RDP==WDP; `pdacf_pcm_prepare()` derives byte order/swab/xor/sample width and programs FPGA + AK4117 format; `pdacf_pcm_trigger()` toggles `PDAUDIOCF_RECORD` and validates external rate/lock.
- Dependencies: ALSA PCM APIs, AK4117 status/register helpers, FPGA register accessors, and format predicates like `snd_pcm_format_little_endian()`.
- Integration role: installs capture-only PCM ops in `snd_pdacf_pcm_new()`, vmalloc-manages the DMA buffer, and connects AK4117 controls via `snd_ak4117_build()`.
- Risks: `pcm_xor` is only conditionally set for unsigned formats and later masked for 24-bit; correctness relies on prior state being sane. Trigger start rejects capture if AK4117 reports unlock or rate mismatch, making external clock state part of stream start semantics.
- Study notes: supported formats include `S16`, packed `S24_3`, and `S32`, but `S32` is treated as 24-bit-on-wire with 4-byte in-memory frames. Buffer/period sizes are large because the card captures through SRAM and threaded IRQ draining.

## `sources/bpf-next/sound/pcmcia/vx/Makefile`
- Purpose: build rules for the Digigram VXpocket PCMCIA ALSA driver.
- Important symbols/configuration: `snd-vxpocket-y := vxpocket.o vxp_ops.o vxp_mixer.o`; `obj-$(CONFIG_SND_VXPOCKET) += snd-vxpocket.o`.
- Dependencies: Kbuild symbol `CONFIG_SND_VXPOCKET`.
- Integration role: assembles the module from probe/lifecycle code, low-level ops, and mixer support.
- Risks: none in logic; changes to object composition directly change exported driver behavior.
- Study notes: no separate firmware-loader object exists here; firmware loading is handled inside `vxp_ops.c` via shared VX core helpers.

## `sources/bpf-next/sound/pcmcia/vx/vxp_mixer.c`
- Purpose: exposes mic-related ALSA controls for VXpocket-family cards, with different behavior for VXPOCKET vs VXP440.
- Important symbols: `vx_mic_level_*` implement 0..8 gain control with TLV dB scale; `vx_mic_boost_*` implement boolean boost for VXP440; `vxp_add_mic_controls()` selects the appropriate control by `_chip->type`.
- Dependencies: ALSA control/TLV APIs, `struct vx_core`, `struct snd_vxpocket`, and low-level setters `vx_set_mic_level()` / `vx_set_mic_boost()`.
- Integration role: plugged into `snd_vxpocket_ops.add_controls`, so VX core calls this while building the control set.
- Risks: `chip->mic_level` is reused as either a level or a boolean boost state depending on card type; code is consistent but easy to misuse elsewhere.
- Study notes: locking is via `_chip->mixer_mutex`, not the lower-level hardware lock used in `vxp_ops.c`, so control state and hardware writes are serialized at the mixer layer.

## `sources/bpf-next/sound/pcmcia/vx/vxp_ops.c`
- Purpose: low-level register, firmware-loading, pseudo-DMA, codec, clock/input-source, and IRQ-ack support for VXpocket hardware.
- Important symbols: `vxp_reg_offset[]` maps VX core register IDs to PCMCIA offsets; `vxp_load_dsp()` handles four firmware stages; `vxp_test_and_ack()` acknowledges memory IRQ via `DIALOG`; `vxp_dma_write/read()` implement pseudo-DMA over the card FIFO.
- Dependencies: shared VX core helpers (`vx_check_isr`, `snd_vx_load_boot_image`, `snd_vx_dsp_boot/load`, IRQ helpers), firmware API, and register bits from `vxpocket.h`.
- Integration role: exports `snd_vxpocket_ops`, the hardware-operations table consumed by `snd_vx_create()` in `vxpocket.c`.
- Risks: firmware download is handshake-heavy and only weakly validates data (mismatches log but do not abort immediately). Pseudo-DMA logic assumes aligned sizes and manual wrap handling. `regCDSP`/`regDIALOG` are software shadows that must stay authoritative.
- Study notes: mic handling differs materially by hardware type. `vxp_change_audio_source()` and `vxp_set_clock_source()` are the main policy hooks the generic VX layer will call during stream/control changes.

## `sources/bpf-next/sound/pcmcia/vx/vxpocket.c`
- Purpose: PCMCIA probe/remove, resource assignment, firmware setup trigger, and module parameter plumbing for VXpocket cards.
- Important symbols/configuration: module params `index[]`, `id[]`, `enable[]`, `ibl[]`; `snd_vxpocket_new()` creates the VX core-backed card and configures PCMCIA resources; `vxpocket_config()` requests I/O, IRQ, enables the device, and switches hardware profile based on `prod_id[1]`.
- Dependencies: PCMCIA core, ALSA card core, generic VX infrastructure (`snd_vx_create`, `snd_vx_setup_firmware`, threaded IRQ handlers), and hardware descriptors from this file plus `vxpocket.h`.
- Integration role: top-level module entry for `snd-vxpocket`; selects VXPocket vs VXP440 hardware struct, sets names, and ties PCMCIA lifecycle to ALSA card lifetime.
- Risks: card-slot tracking uses a global bitmask `card_alloc`; failures must unwind that state correctly. String comparison on `link->prod_id[1]` is the only visible hardware variant selector here.
- Study notes: actual PCM/control creation is delegated to the shared VX layer after `snd_vx_setup_firmware()`. `vxpocket_release()` only frees IRQ and disables the device; card teardown is in `vxpocket_detach()`.

## `sources/bpf-next/sound/pcmcia/vx/vxpocket.h`
- Purpose: private header for the VXpocket driver, defining per-card state and register bit constants.
- Important symbols: `struct snd_vxpocket` extends `struct vx_core` with port base, mic state, software register shadows, card index, and `pcmcia_device *`; `to_vxpocket()` is the core/container cast helper.
- Dependencies: `sound/vx_core.h` and PCMCIA headers.
- Integration role: shared contract between `vxpocket.c`, `vxp_ops.c`, and `vxp_mixer.c`; exported low-level hooks and mic-control helpers are declared here.
- Risks: `regCDSP` and `regDIALOG` shadow write-only or stateful registers, so any direct hardware writes outside these helpers can desynchronize state.
- Study notes: constants are split between CDSP, MEMIRQ, and DIALOG register semantics; the comments distinguish read vs write meaning for overlapping bits.

## `sources/bpf-next/sound/ppc/Kconfig`
- Purpose: Kconfig menu for PowerPC ALSA drivers.
- Important symbols/configuration: `SND_PPC` menu, `SND_POWERMAC`, `SND_POWERMAC_AUTO_DRC`, `SND_PS3`, and `SND_PS3_DEFAULT_START_DELAY`.
- Dependencies: PowerPC platform symbols (`PPC`, `PPC_PMAC`, `PS3_PS3AV`) and ALSA core selects (`SND_PCM`, `SND_VMASTER`).
- Integration role: gates compilation of `snd-powermac` and `snd_ps3`, and exposes the default PS3 startup silence delay used in code.
- Risks: `SND_POWERMAC_AUTO_DRC` has behavior impact but its implementation is not in the visible subset. `SND_PS3_DEFAULT_START_DELAY` feeds runtime latency directly.
- Study notes: `SND_POWERMAC` defaults to built-in on PPC; `SND_PS3` defaults to module.

## `sources/bpf-next/sound/ppc/Makefile`
- Purpose: build rules for ALSA PowerPC drivers.
- Important symbols/configuration: `snd-powermac-y := powermac.o pmac.o awacs.o burgundy.o daca.o tumbler.o keywest.o beep.o`; module objects for `CONFIG_SND_POWERMAC` and `CONFIG_SND_PS3`.
- Dependencies: Kbuild config symbols.
- Integration role: shows the powermac driver is layered from a platform front-end plus chip-specific mixer/back-end files and shared DMA/core code.
- Risks: object composition matters; visible subset excludes `tumbler.o` source but build still includes it.
- Study notes: `snd_ps3.o` is standalone; Powermac is multi-object and architecture-specific.

## `sources/bpf-next/sound/ppc/awacs.c`
- Purpose: low-level control and mixer implementation for AWACS/Screamer-based PowerMac audio hardware, including optional external amp handling and automute.
- Important symbols: `snd_pmac_awacs_write[_reg]()` perform codec command writes; `screamer_recalibrate()` handles resume recalibration; `AWACS_VOLUME`/`AWACS_SWITCH` macros generate mixer controls; `snd_pmac_awacs_init()` picks machine-specific mixer layouts and callbacks.
- Dependencies: `pmac.h`/`awacs.h`, Open Firmware machine checks, optional CUDA/ADB support for external amp control, ALSA control APIs.
- Integration role: selected by `powermac.c` for `PMAC_AWACS`/`PMAC_SCREAMER`; fills `chip->set_format`, suspend/resume hooks, mixer controls, and automute handlers.
- Risks: mixer selection is heavily model-specific via `of_machine_is_compatible()`. External amp path uses polling CUDA requests. `snd_pmac_awacs_put_volume()` returns `oldval != reg`, which looks suspicious because change detection should likely compare `oldval` and `val`.
- Study notes: `chip->awacs_reg[]` is the authoritative register cache. Automute behavior differs for iMac generations and external-amp systems, so headphone-detection semantics are model-dependent.

## `sources/bpf-next/sound/ppc/awacs.h`
- Purpose: register layout and bit definitions for AWACS/Screamer codec/control hardware.
- Important symbols: `struct awacs_regs`, codec control/status masks, mux/gain/volume bitfields, sample-rate encodings, port-sense bits, and Screamer-specific mic boost definitions.
- Dependencies: consumed by `pmac.c` and `awacs.c`.
- Integration role: defines the MMIO contract for the PowerMac AWACS backend and the cached `awacs_reg[]` fields manipulated throughout the driver.
- Risks: many macros overlap semantically across machine variants; misuse of shift/mask pairs would silently program wrong mixer routes.
- Study notes: the file mixes generic control-register bits with address-specific codec-register field definitions; `MASK_PAROUT*` and port-sense bits are especially platform-specific.

## `sources/bpf-next/sound/ppc/beep.c`
- Purpose: implements the legacy PowerMac beep as a PCM-driven synthesized tone plus an ALSA mixer control for beep volume.
- Important symbols: `struct pmac_beep` stores synthesized waveform state and DMA buffer; `snd_pmac_beep_event()` handles `EV_SND` bell/tone events, generates stereo samples into a coherent DMA buffer, and starts playback through `snd_pmac_beep_dma_start()`.
- Dependencies: input subsystem, DMA coherent allocation, ALSA control layer, and PMac DMA helpers from `pmac.c`.
- Integration role: optional feature attached from `powermac.c` after PCM init; uses the main playback DMA engine when no PCM playback/capture is active.
- Risks: beep playback is refused while PCM streams are running, and it shares playback hardware state. The fixed waveform and buffer size imply coarse tone synthesis.
- Study notes: the buffer is stereo-interleaved 16-bit samples at `22050 Hz`; volume is stored as 0..100 and applied by scaling a precomputed 256-sample waveform table.

## `sources/bpf-next/sound/ppc/burgundy.c`
- Purpose: low-level mixer and register programming for Burgundy-based PowerMac audio hardware.
- Important symbols: `snd_pmac_burgundy_wcw/rcw/wcb/rcb()` implement multi-byte register accesses through the AWACS-compatible command window; `BURGUNDY_*` macros generate ALSA controls for word/byte volume, gain, and switches; `snd_pmac_burgundy_init()` writes defaults and builds the control set.
- Dependencies: `pmac.h`, `burgundy.h`, Open Firmware compatibility checks, ALSA controls.
- Integration role: chosen by `powermac.c` for `PMAC_BURGUNDY`; installs model-specific mixers and automute callbacks.
- Risks: register programming is timing-sensitive with short busy/extend waits. Mixer definitions encode addresses and bit positions in `private_value`, making mistakes hard to audit. `chip->master_sw_ctl` is reassigned multiple times during setup, so only the latest control remains referenced for notifications.
- Study notes: iMac vs non-iMac paths materially differ in input/output routing. Unlike AWACS, Burgundy control reads back hardware state instead of relying only on a software register cache.

## `sources/bpf-next/sound/ppc/burgundy.h`
- Purpose: address map, defaults, output-enable bits, headphone-detect masks, and volume offset constants for Burgundy hardware.
- Important symbols: `MASK_ADDR_BURGUNDY_*` register addresses, `DEF_BURGUNDY_*` initialization values, `BURGUNDY_OUTPUT_*` output-enable bits, and `BURGUNDY_VOLUME_OFFSET`.
- Dependencies: used directly by `burgundy.c`.
- Integration role: keeps the hard-coded Burgundy register programming table and machine-dependent defaults out of the implementation file.
- Risks: one alias appears odd: `MASK_ADDR_BURGUNDY_GAINMODEM` maps to `MASK_ADDR_BURGUNDY_VOLCH4`, not `GAINCH4`; if intentional it is hardware-specific, if not it is subtle.
- Study notes: volume semantics are offset-based rather than plain linear 0..N, which is why read/write helpers add/subtract `BURGUNDY_VOLUME_OFFSET`.

## `sources/bpf-next/sound/ppc/daca.c`
- Purpose: mixer and I2C programming for DACA-based PowerMac audio.
- Important symbols: `struct pmac_daca` wraps a `pmac_keywest` transport plus left/right volume, deemphasis, and amp state; `daca_init_client()` sets device defaults; `daca_set_volume()` writes both channel volume bytes and deemphasis bit.
- Dependencies: I2C SMBus API, `snd_pmac_keywest_*` transport helpers, ALSA controls, and PowerMac mixer lifetime hooks.
- Integration role: selected by `powermac.c` for `PMAC_DACA`; allocates mixer state, binds to Keywest I2C, exposes three controls, and installs a resume hook.
- Risks: mixer writes are best-effort; some I2C write failures only return `-EINVAL` after logging. The driver requests `i2c-powermac` via `request_module()` and depends on global Keywest transport state.
- Study notes: DACA has playback only in this subset; `chip->can_capture` is disabled in `pmac.c`. Volume maximum is `0x38`, matching control limits.

## `sources/bpf-next/sound/ppc/keywest.c`
- Purpose: shared Keywest I2C glue for PowerMac audio codecs/controllers.
- Important symbols: global `keywest_ctx` and `keywest_probed`; `snd_pmac_keywest_init()` registers a small I2C driver and, if necessary, instantiates a `"keywest"` client on matching `"mac-io"` adapters; `snd_pmac_tumbler_post_init()` invokes the codec-specific `init_client`.
- Dependencies: Linux I2C core, `pmac_keywest` definition from `pmac.h`, and codec-specific callbacks stored in that struct.
- Integration role: common transport layer for DACA and visible Tumbler post-init flow; centralizes binding and cleanup.
- Risks: only one global `keywest_ctx` is supported, so concurrent users are excluded by design. `keywest_probed` is never visibly reset here, so reuse semantics depend on driver lifetime assumptions.
- Study notes: this is explicitly described as a hack around bus numbering/device instantiation. If `i2c-powermac` already created the device, this layer just captures the client.

## `sources/bpf-next/sound/ppc/pmac.c`
- Purpose: shared PowerMac ALSA core: hardware detection, DBDMA setup, PCM streaming, interrupts, beep DMA support, resource mapping, and suspend/resume.
- Important symbols: `snd_pmac_new()` detects hardware, maps MMIO/DBDMA, allocates command rings, and registers IRQs; `snd_pmac_pcm_prepare/trigger/pointer()` implement duplex PCM on DBDMA; `snd_pmac_pcm_update()` advances periods from IRQ context and handles `DEAD` DMA via `emergency_dbdma`.
- Dependencies: OF/device-tree APIs, PCI/mac-io lookup, DBDMA registers, ALSA PCM/device core, chip-specific callbacks in `struct snd_pmac`.
- Integration role: foundation used by `powermac.c` and all chip-specific backends (`awacs`, `burgundy`, `daca`, visible declarations for tumbler). It owns stream state, buffer commands, automute controls, and low-level power control.
- Risks: hardware detection is platform-fragile and model-specific. The `emergency_dbdma` global is shared process-wide. Stream constraint coupling is manual through `cur_freqs`/`cur_formats`, with some more precise hw rules left disabled.
- Study notes: sample-rate support is extracted from device tree when present; Tumbler/Snapper force a 44.1 kHz table here. PCM uses cyclic DBDMA command lists rather than per-period reprogramming.

## `sources/bpf-next/sound/ppc/pmac.h`
- Purpose: shared private header for PowerMac audio drivers.
- Important symbols: `struct pmac_dbdma`, `struct pmac_stream`, `enum snd_pmac_model`, `struct snd_pmac`, and `struct pmac_keywest`; exported prototypes for common init/PCM/beep/power functions.
- Dependencies: ALSA control/PCM headers, AWACS register definitions, ADB/CUDA/PMU, DBDMA, OF, and PMac platform support.
- Integration role: the common state container tying together frontend probe code, shared DMA core, chip-specific mixer backends, and optional I2C codec transport.
- Risks: `struct snd_pmac` is large and callback-heavy; many fields are meaningful only for some models, so lifecycle/order assumptions matter.
- Study notes: `playback` and `capture` each maintain allowed format/frequency masks to approximate half/full duplex capability constraints. `PMAC_SUPPORT_AUTOMUTE` is enabled unconditionally in this header for this build.

## `sources/bpf-next/sound/ppc/powermac.c`
- Purpose: ALSA platform-driver frontend for PowerMac onboard sound.
- Important symbols/configuration: module params `index`, `id`, `enable_beep`; `snd_pmac_probe()` creates the card, calls `snd_pmac_new()`, dispatches to the model-specific init function, creates PCM, optionally attaches beep, then registers the card.
- Dependencies: platform bus, shared PMac core/header files, and chip-specific init functions from this directory.
- Integration role: top-level binding layer that turns detected hardware model into card names and backend initialization, and wires suspend/resume through `snd_pmac_suspend/resume`.
- Risks: unsupported or partially initialized models unwind through `snd_card_free()`, so backend init must leave ownership consistent. Tumbler post-init is a second stage and can fail after mixer setup.
- Study notes: this file does not itself detect hardware; it trusts `snd_pmac_new()` and only formats user-visible names and chooses the backend.

## `sources/bpf-next/sound/ppc/snd_ps3.c`
- Purpose: full ALSA playback driver for PS3 audio hardware, using MMIO, LV1/PS3 hypervisor services, PS3 AV setting control, and a staged DMA engine feeding serial/SPDIF output.
- Important symbols: global singleton `the_card`; `snd_ps3_program_dma()` fills eight DMA channels in 4-stage stereo bursts; `snd_ps3_interrupt()` handles buffer-empty/underflow recovery; `snd_ps3_set_avsetting()` maps ALSA rate/format to `ps3av` settings; probe/remove manage MMIO, DMA region, IRQ, PCM, and null buffer.
- Dependencies: PS3 platform bus, LV1 calls, `ps3av` audio APIs, ALSA PCM/control core, DMA mapping, and register macros from `snd_ps3_reg.h`.
- Integration role: standalone PowerPC ALSA driver enabled by `CONFIG_SND_PS3`; exposes one playback-only PCM device named `"SPDIF"` plus IEC958 controls.
- Risks: singleton global design assumes one device. DMA stop/clear recovery is timing-sensitive and may force-stop transfers. Silent prefill and start-delay directly trade startup latency for lock stability.
- Study notes: ALSA buffer is treated as non-interleaved stereo halves in memory, matching how DMA source pointers for L/R are managed. SPDIF status bytes are user-modifiable via controls and are applied when AV settings change.

## `sources/bpf-next/sound/ppc/snd_ps3.h`
- Purpose: private definitions for the PS3 ALSA driver.
- Important symbols: `enum snd_ps3_dma_filltype`, `enum snd_ps3_ch`, `struct snd_ps3_avsetting_info`, `struct snd_ps3_card_info`, plus FIFO/DMA sizing constants.
- Dependencies: Linux IRQ types and PS3 system bus types referenced by the struct fields.
- Integration role: shared state definition for `snd_ps3.c`, describing MMIO mapping, IRQ, AV settings, DMA ring tracking, null buffer, and runtime flags.
- Risks: DMA bookkeeping stores raw pointers for both channels and assumes the ALSA buffer is split evenly into left/right halves.
- Study notes: `SND_PS3_PCM_PREALLOC_SIZE` and `SND_PS3_DMA_REGION_SIZE` derive directly from DMAC block limits and the extra null buffer requirement.

## `sources/bpf-next/sound/ppc/snd_ps3_reg.h`
- Purpose: exhaustive register offsets, field masks, and bit semantics for the PS3 audio block.
- Important symbols: MMIO offsets for interrupt/config, DMAC, 3-wire output, and SPDIF registers; `PS3_AUDIO_KICK_*` state/event fields; FIFO destination macros like `PS3_AUDIO_AO_3W_LDATA()`.
- Dependencies: consumed exclusively by `snd_ps3.c` in this subset.
- Integration role: hardware ABI description for the PS3 driver; almost every MMIO access in `snd_ps3.c` is expressed through these macros.
- Risks: this file is dense and low-level; field polarity and write semantics vary (`RWIVF` style annotations), so misuse can break DMA or output routing silently.
- Study notes: the long comments are valuable because driver logic in `snd_ps3.c` closely follows these state machines, especially `KICK` status/event handling and audio-port interrupt behavior.
