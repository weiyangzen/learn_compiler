## `sources/bpf-next/sound/pci/ctxfi/cthw20k2.c`
- Purpose: core EMU20K2 hardware backend for `ctxfi`; fills a large `struct hw` vtable (`ct20k2_preset`) with chip register programming, PCI/MMIO lifecycle, IRQ, timer, SRC/AMIXER/DAIO resource accessors, GPIO/I2C codec control, and suspend/resume hooks.
- Important symbols/config: `struct hw20k2`; many register field masks (`SRCCTL_*`, `ATXCTL_*`, `PLLCTL_*`, etc.); control-block structs for SRC, AMIXER, DAIO, managers; `hw_card_init()`, `hw_daio_init()`, `hw_trn_init()`, `hw_pll_init()`, `hw_dac_init()`, `hw_adc_init()`, `ct_20k2_interrupt()`, `create_20k2_hw_obj()`.
- Dependencies/integration: depends on `cthardware.h`, `ct20k2reg.h`, Linux PCI/IO/IRQ APIs, and higher-level managers that call the vtable methods in `ctsrc.c`, `ctresource.c`, `cttimer.c`, mixer/PCM setup. It is the ABI-critical layer translating generic resource operations into exact MMIO register sequences.
- Risks/study notes: heavy magic numbers and model-specific branches (`CTSB1270`, `CTOK0010`); several busy-wait loops and timing-sensitive `mdelay/msleep/usleep_range`; comments note possible mismatches with channel counts/spec; I2C init/uninit paths are easy to break because they manage chip lock state and codec reset sequencing.

## `sources/bpf-next/sound/pci/ctxfi/cthw20k2.h`
- Purpose: minimal public constructor/destructor interface for the 20k2 hardware object.
- Important symbols/deps: includes `cthardware.h`; exports `create_20k2_hw_obj()` and `destroy_20k2_hw_obj()`.
- Integration/study notes: this is the handoff point from generic card logic to the chip-specific backend; no policy here, only object lifecycle.

## `sources/bpf-next/sound/pci/ctxfi/ctimap.c`
- Purpose: generic linked-list management for input mapper chains used by resource managers.
- Important symbols/config: `input_mapper_add()`, `input_mapper_delete()`, `free_input_mapper_list()`; maintains sorted order by `slot`, updates `next` links, and invokes caller-supplied `map_op()` to push mapper RAM changes.
- Dependencies/integration: uses Linux `list_head`; called by `srcimp_mgr` in `ctsrc.c` to maintain hardware input-mapper tables.
- Risks/study notes: correctness depends on caller providing stable `entry->addr/slot`; list/head edge cases are handled manually, so wraparound behavior at head/tail is worth tracing before changing.

## `sources/bpf-next/sound/pci/ctxfi/ctimap.h`
- Purpose: declares the generic mapper node and helper APIs.
- Important symbols: `struct imapper { slot, user, addr, next, list; }`, plus add/delete/free function prototypes.
- Integration/study notes: `addr` is the mapper RAM index and `next` forms the hardware chain; consumers should treat list order and `next` programming as coupled.

## `sources/bpf-next/sound/pci/ctxfi/ctmixer.c`
- Purpose: ALSA mixer/control implementation for `ctxfi`; builds software-facing controls on top of internal AMIXER/SUM resources and card capability callbacks.
- Important symbols/config: enums mapping ALSA controls to internal mixer resources (`CT_AMIXER_CTL`, `CTALSA_MIXER_CTL`); `ct_kcontrol_init_table`; handlers like `ct_alsa_mix_volume_get/put()`, `ct_alsa_mix_switch_get/put()`, `ct_spdif_get/put()`, `ct_mixer_topology_build()`, `ct_mixer_get_resources()`, `ct_alsa_mix_create()`.
- Dependencies/integration: depends on `ctatc.h`, `ctresource.h`, `ctamixer.h`, ALSA control APIs, and `ct_atc` callbacks for mute/source switching/SPDIF status. It wires DSP mixer resources into user-visible ALSA controls and into PCM routing.
- Risks/study notes: file-scope `kctls[2]` is explicitly called out as unsafe for multi-card scenarios; many behaviors are capability-gated and model-specific; playback master/PCM changes intentionally mirror multiple AMIXER instances, so volume semantics span more than one control block.

## `sources/bpf-next/sound/pci/ctxfi/ctmixer.h`
- Purpose: mixer object definition and public creation/destruction API.
- Important symbols: `INIT_VOL`, `enum MIXER_PORT_T`, `struct ct_mixer` with `amixers`, `sums`, `switch_state`, routing helpers, and optional resume hook.
- Integration/study notes: this is the glue between higher-level `ct_atc` routing and lower-level AMIXER/SUM resources.

## `sources/bpf-next/sound/pci/ctxfi/ctpcm.c`
- Purpose: ALSA PCM device implementation for `ctxfi` playback/capture streams, including SPDIF passthrough handling and timer hookup.
- Important symbols/config: `ct_pcm_playback_hw`, `ct_spdif_passthru_playback_hw`, `ct_pcm_capture_hw`; open/close/prepare/trigger/pointer ops; `ct_atc_pcm_free_substream()`; `ct_alsa_pcm_create()` with per-device chmap selection.
- Dependencies/integration: relies on `ct_atc` methods for resource allocation, prepare/start/stop/position, and on `cttimer.c` for period notifications. It exposes the DSP transport abstractions as ALSA PCM devices.
- Risks/study notes: `hw_params` only releases prior resources, actual engine setup is delegated elsewhere; `FRONT` playback expands to 8 channels; trigger handlers accept unsupported commands by doing nothing or stopping, so behavior audit belongs in `ct_atc` methods.

## `sources/bpf-next/sound/pci/ctxfi/ctpcm.h`
- Purpose: public declaration for ALSA PCM device creation.
- Important symbols/deps: includes `ctatc.h`; exports `ct_alsa_pcm_create()`.
- Integration/study notes: thin boundary between card orchestration and PCM implementation.

## `sources/bpf-next/sound/pci/ctxfi/ctresource.c`
- Purpose: generic bitmap-based allocator and initializer for chip resources (`SRC`, `SRCIMP`, `AMIXER`, `SUM`, `DAIO`).
- Important symbols/config: `get_resource()/put_resource()`, `mgr_get_resource()/mgr_put_resource()`, `rsc_init()/rsc_uninit()`, `rsc_mgr_init()/rsc_mgr_uninit()`, `offset_in_audio_slot_block`, generic `rsc_ops`.
- Dependencies/integration: uses `cthardware.h` manager/resource-control-block callbacks; higher-level managers such as `ctsrc.c` build on this for actual typed resources.
- Risks/study notes: contiguous allocation is first-fit over a raw bitmap; `rsc_next_conj()` derives conjugate spacing from `msr` bit layout, so invalid/non-power-of-two `msr` assumptions would ripple into audio slot addressing.

## `sources/bpf-next/sound/pci/ctxfi/ctresource.h`
- Purpose: shared type system for generic hardware resources and managers.
- Important symbols: `enum RSCTYP`, `struct rsc`, `struct rsc_ops`, `struct rsc_mgr`, and init/get/put APIs.
- Integration/study notes: bitfield layout in `struct rsc` encodes resource identity compactly; most other `ctxfi` resource managers embed or wrap these types.

## `sources/bpf-next/sound/pci/ctxfi/ctsrc.c`
- Purpose: resource-manager implementation for sample-rate converters (`SRC`) and SRC input mappers (`SRCIMP`).
- Important symbols/config: `struct src` default config paths for `MEMRD`, `MEMWR`, `ARCRW`; `src_commit_write()` conjugate propagation; `src_mgr_create()/destroy()`; `srcimp_map()/unmap()`, `srcimp_mgr_create()/destroy()`, `srcimp_map_op()`.
- Dependencies/integration: layers on `ctresource.*`, `ctimap.*`, and `struct hw` vtable methods from `cthw20k2.c`. It allocates/programs DSP SRC channels and mapper RAM that feed PCM, mixer, and ring paths.
- Risks/study notes: conjugate programming depends on `conj_mask = hw->src_dirty_conj_mask()`; manager code mixes spinlocks with hardware commits and list manipulation; `MEMRD` allocates multiple contiguous `struct src` objects while other modes allocate one, so lifetime assumptions differ by mode.

## `sources/bpf-next/sound/pci/ctxfi/ctsrc.h`
- Purpose: declarations for SRC/SRCIMP resource objects, descriptors, ops, and manager APIs.
- Important symbols: `SRC_STATE_*`, `SRC_SF_*`, `enum SRCMODE`, `struct src`, `struct src_desc`, `struct src_mgr`, `struct srcimp`, `struct srcimp_desc`, `struct srcimp_mgr`.
- Integration/study notes: this header defines the main DSP-routing abstractions used elsewhere in `ctxfi`; `msr` and `multi` fields are central to interleave/conjugate behavior.

## `sources/bpf-next/sound/pci/ctxfi/cttimer.c`
- Purpose: period-timer subsystem for `ctxfi`, with either a system `timer_list` backend or native X-Fi hardware wallclock/tick IRQ backend.
- Important symbols/config: module param `use_system_timer`; `struct ct_timer`, `struct ct_timer_instance`; `ct_systimer_*` and `ct_xfitimer_*` ops; `ct_timer_new()`, `ct_timer_interrupt()`, instance start/stop/prepare/free helpers.
- Dependencies/integration: uses `ctatc.h`, `cthardware.h`, ALSA substreams, and `hw->set_timer_irq/set_timer_tick/get_wc` provided by the hardware backend. PCM streams in `ctpcm.c` allocate per-stream timer instances.
- Risks/study notes: concurrency is subtle: two locks (`lock`, `list_lock`), deferred `reprogram`, and IRQ-vs-list traversal; hardware timer math assumes 48 kHz wallclock; fallback system timer intentionally adds slack to avoid overrun edge cases.

## `sources/bpf-next/sound/pci/ctxfi/cttimer.h`
- Purpose: public API for timer manager and timer instances.
- Important symbols: opaque `struct ct_timer`, `struct ct_timer_instance`, plus `ct_timer_new/free`, `ct_timer_instance_new/free`, `ct_timer_start/stop/prepare`.
- Integration/study notes: consumers should treat instances as per-stream objects owned by the PCM runtime lifecycle.

## `sources/bpf-next/sound/pci/ctxfi/ctvmem.c`
- Purpose: device virtual-memory manager for `ctxfi`, used to map ALSA scatter-gather buffers into the card page table.
- Important symbols/config: `CT_PTES_PER_PAGE`, `CT_ADDRS_PER_PAGE`; block allocator `get_vm_block()/put_vm_block()`; mapping API `ct_vm_map()/ct_vm_unmap()`; constructor/destructor `ct_vm_create()/ct_vm_destroy()`.
- Dependencies/integration: depends on ALSA SG buffer helpers, PCI DMA page allocation, and later supplies physical PTP addresses to `hw_trn_init()` in the hardware backend.
- Risks/study notes: only `CT_PTP_NUM == 1`, so device VA space is limited to one page-table page’s coverage; free-list coalescing logic is manual; unmap only frees bookkeeping, so callers must ensure hardware is quiescent first.

## `sources/bpf-next/sound/pci/ctxfi/ctvmem.h`
- Purpose: declarations for card virtual-memory/page-table management.
- Important symbols: `CT_PTP_NUM`, `CT_PAGE_SIZE/SHIFT/ALIGN`, `struct ct_vm_block`, `struct ct_vm` with `map`, `unmap`, `get_ptp_phys`.
- Integration/study notes: page size is fixed to 4 KiB to match chip handling used here; `get_ptp_phys()` is part of the transport setup contract.

## `sources/bpf-next/sound/pci/ctxfi/xfi.c`
- Purpose: top-level PCI driver module for Creative X-Fi cards, selecting 20K1 vs 20K2 backends and creating ALSA card instances.
- Important symbols/config: module params `reference_rate`, `multiple`, `index`, `id`, `enable`, `subsystem`; PCI ID table `ct_pci_dev_ids`; `ct_card_probe()/remove()`; PM hooks forwarding to `ct_atc`.
- Dependencies/integration: depends on `ctatc.h` and `cthardware.h`; probe creates `snd_card`, validates module params, calls `ct_atc_create()`, then `ct_atc_create_alsa_devs()`.
- Risks/study notes: `dev` is static and global across probes; invalid module params are coerced with warnings; actual chip/card differentiation happens below this layer.

## `sources/bpf-next/sound/pci/echoaudio/Makefile`
- Purpose: Kbuild manifest for all Echoaudio PCI driver modules.
- Important symbols/config: per-card composite object lists (`snd-darla20-y`, `snd-echo3g-y`, etc.) and `obj-$(CONFIG_...)` bindings.
- Integration/study notes: each card-specific top file includes shared `.c` fragments at compile time; build composition is macro-driven rather than using shared library objects.

## `sources/bpf-next/sound/pci/echoaudio/darla20.c`
- Purpose: card-specialization entry file for Darla20 using the shared Echoaudio framework.
- Important symbols/config: card feature macros (`ECHOGALS_FAMILY`, `ECHOCARD_DARLA20`, `ECHOCARD_HAS_MONITOR`), pipe/bus index constants, firmware declaration `MODULE_FIRMWARE("ea/darla20_dsp.fw")`, PCI ID table, `pcm_hardware_skel`.
- Dependencies/integration: includes shared implementations `darla20_dsp.c`, `echoaudio_dsp.c`, `echoaudio.c`; macros shape those generic sources at compile time.
- Risks/study notes: functionality is mostly determined by preprocessor feature flags; hardware limits like `periods_max` are justified by DSP instruction-page capacity in comments.

## `sources/bpf-next/sound/pci/echoaudio/darla20_dsp.c`
- Purpose: Darla20-specific low-level DSP/card operations plugged into the generic Echoaudio core.
- Important symbols/config: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()` stub, `set_sample_rate()`.
- Dependencies/integration: called from shared `echoaudio.c` lifecycle; uses common helpers like `init_dsp_comm_page()`, `load_firmware()`, `wait_handshake()`, `send_vector()`.
- Risks/study notes: only 44.1/48 kHz are meaningful; sample-rate function updates both clock and SPDIF status fields with “no change” optimization; no ASIC path simplifies bring-up.

## `sources/bpf-next/sound/pci/echoaudio/darla24.c`
- Purpose: Darla24 card-specialization entry file for the shared Echoaudio stack.
- Important symbols/config: feature macros add external clock, nominal level, super-interleave; firmware `ea/darla24_dsp.fw`; two subsystem IDs; wider `pcm_hardware_skel` up to 96 kHz and 8 channels.
- Dependencies/integration: same compile-time composition pattern as Darla20, but with `darla24_dsp.c`.
- Risks/study notes: card capabilities are almost entirely macro-controlled here; multi-rate behavior lives in DSP-specific code.

## `sources/bpf-next/sound/pci/echoaudio/darla24_dsp.c`
- Purpose: Darla24-specific DSP operations for init, clock detection, sample-rate setting, and input clock switching.
- Important symbols/config: `init_hw()`, `detect_input_clocks()`, `set_sample_rate()` with explicit rate-to-clock mapping, `set_input_clock()` allowing internal or `ECHO_CLOCK_ESYNC`.
- Dependencies/integration: hooks into the generic Echoaudio runtime and uses shared DSP handshake/vector helpers.
- Risks/study notes: invalid rates return `-EINVAL`; external-clock mode causes `set_sample_rate()` to substitute `GD24_EXT_SYNC`; state transitions rely on DSP comm-page fields matching firmware expectations.

## `sources/bpf-next/sound/pci/echoaudio/echo3g.c`
- Purpose: Echo3G/Gina3G/Layla3G card-specialization entry file.
- Important symbols/config: 3G-family feature macros (`ECHOCARD_HAS_ASIC`, digital mode switch, ADAT, MIDI, phantom power, etc.); firmware trio (`loader_dsp`, `echo3g_dsp`, `3g_asic`); PCI ID table; broad `pcm_hardware_skel`.
- Dependencies/integration: composes `echo3g_dsp.c`, `echoaudio_dsp.c`, `echoaudio_3g.c`, `echoaudio.c`, `midi.c`; external box type further refines runtime channel counts.
- Risks/study notes: pipe/bus macros resolve through `chip->px_*`/`bx_*`, so runtime topology depends on detected box type rather than fixed constants.

## `sources/bpf-next/sound/pci/echoaudio/echo3g_dsp.c`
- Purpose: 3G-family board initialization and selected feature controls, especially external-box detection and phantom power.
- Important symbols/config: `init_hw()` loads firmware and interprets returned box type to set channel counts/capabilities; `set_mixer_defaults()` seeds digital/SPDIF state; `set_phantom_power()`.
- Dependencies/integration: relies on helpers implemented in `echoaudio_3g.c` (`load_asic`, `write_control_reg`, etc.) and shared Echoaudio core.
- Risks/study notes: `local_irq_enable()` in init is unusual and worth scrutiny; returned firmware result doubles as box-type discriminator, so error-vs-box-type handling is tightly coupled.

## `sources/bpf-next/sound/pci/echoaudio/echoaudio.c`
- Purpose: generic Echoaudio ALSA driver core shared by many card variants; handles firmware cache, PCM setup, controls, IRQ service, probe/remove, and suspend/resume.
- Important symbols/config: module params `index/id/enable`; `pcm_open()/init_engine()/pcm_prepare()/pcm_trigger()/pcm_pointer()`; ALSA control handlers for gains, nominal levels, monitor/vmixer, digital mode, SPDIF mode, clock source, phantom power, VU meters; `snd_echo_interrupt()`, `snd_echo_create()`, `__snd_echo_probe()`.
- Dependencies/integration: heavily parameterized by preprocessor feature macros from per-card `.c` files and by low-level card hooks declared in `echoaudio.h` / included DSP sources. It is the main integration layer binding firmware, DSP transport, controls, and ALSA devices.
- Risks/study notes: compile-time variability is large, so behavior differs materially per card build; rate-setting is globally serialized via `mode_mutex/opencount`; period detection uses DMA counters and no hardware stream ID, so IRQ scans all active substreams.

## `sources/bpf-next/sound/pci/echoaudio/echoaudio.h`
- Purpose: central shared header for Echoaudio cards, defining architecture, card constants, capabilities, runtime state, and low-level helper prototypes.
- Important symbols/config: subsystem IDs (`DARLA20`, `ECHO3G`, etc.), clock and digital-mode enums/bitmasks, gain ranges, pipe states, `struct audiopipe`, `struct audioformat`, `struct echoaudio`, plus many inline pipe/bus count helpers.
- Dependencies/integration: included by per-card top files and shared core/DSP fragments; macros set before inclusion control structure semantics and helper behavior.
- Risks/study notes: many semantics are macro-dependent (`PX_*`, `BX_*`, feature flags), so understanding a given compiled driver requires reading the card-specific preamble first; `struct echoaudio` is large and stateful, spanning DSP, ALSA, MIDI, and PM concerns.

## `sources/bpf-next/sound/pci/echoaudio/echoaudio_3g.c`
- Purpose: shared low-level support for 3G-family Echoaudio cards: ASIC load/test, digital mode changes, clock detection/selection, SPDIF control-bit programming, and sample-rate control.
- Important symbols/config: `check_asic_status()`, `write_control_reg()`, `set_digital_mode()`, `set_spdif_bits()`, `set_professional_spdif()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `dsp_set_digital_mode()`.
- Dependencies/integration: used by `echo3g_dsp.c` and the generic core; operates through DSP comm-page registers and shared handshake/vector helpers.
- Risks/study notes: many operations require all pipes closed or force internal clock fallback; ADAT vs SPDIF mode alters valid clocks and sample-rate limits; control register bit-twiddling is dense and firmware-contract-sensitive.
