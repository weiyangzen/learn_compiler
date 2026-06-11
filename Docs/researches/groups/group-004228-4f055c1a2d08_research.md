## `sources/bpf-next/sound/isa/ad1816a/ad1816a.c`
Purpose: top-level ALSA ISA PnP driver for AD1815/AD1816A-family cards. It owns module parameters, PnP ID matching, card creation, and optional MPU-401/OPL3 attachment.

- Important symbols: `snd_ad1816a_pnpids` enumerates supported PnP cards; `snd_card_ad1816a_pnp()` activates audio and MPU devices and fills global resource arrays; `snd_card_ad1816a_probe()` builds the `snd_card`, creates the codec via `snd_ad1816a_create()`, then adds PCM, mixer, timer, MPU, and OPL3 pieces.
- Configuration surface: per-card module params `index`, `id`, `enable`, `clockfreq`; runtime resource arrays `port`, `mpu_port`, `fm_port`, `irq`, `mpu_irq`, `dma1`, `dma2`. `clockfreq` is only applied if in `[5000,100000]`.
- Dependencies: ALSA core/card lifecycle, PnP core, AD1816A low-level library (`sound/ad1816a.h`), optional `mpu401` and `opl3` helpers.
- Integration role: thin orchestration layer above `ad1816a_lib.c`; PnP probe hands concrete ports/IRQs/DMAs to low-level chip setup, then registers optional MIDI/FM subdevices if PnP exposed them.
- Risks: uses shared static `dev` index in `snd_ad1816a_pnp_detect()`; failures after partial PnP activation rely on devm/driver teardown rather than explicit rollback. `sprintf(card->longname, ...)` assumes fixed ALSA buffer is sufficient.
- Study notes: suspend/resume delegates to chip-level save/restore. Driver registration is guarded by `ad1816a_devices`, so module init unregisters itself if no matching cards were actually instantiated.

## `sources/bpf-next/sound/isa/ad1816a/ad1816a_lib.c`
Purpose: hardware-facing implementation for AD1816A-family codecs, covering register I/O, PCM engine, timer, interrupt handling, probe, power management, and mixer controls.

- Important symbols: `snd_ad1816a_busy_wait()` gates all register access on chip readiness; `snd_ad1816a_read()/write()` implement indirect register protocol; `snd_ad1816a_create()` reserves port/IRQ/DMA and initializes chip state; `snd_ad1816a_pcm()`, `snd_ad1816a_timer()`, and `snd_ad1816a_mixer()` expose ALSA interfaces.
- PCM path: `snd_ad1816a_*_prepare()` programs ISA DMA and sample rate/base counts; `snd_ad1816a_trigger()` toggles playback/capture enable bits; pointer callbacks read ISA DMA position; interrupt handler dispatches `snd_pcm_period_elapsed()` and timer ticks based on pending bits.
- Mixer/control model: custom `SINGLE`/`DOUBLE` control macros pack register metadata into `private_value`; controls directly read/write codec registers under `chip->lock`; TLV dB scales are declared for ALSA userspace volume mapping.
- Dependencies: ALSA PCM/timer/control layers, ISA DMA helpers (`snd_dma_program`, `snd_dma_pointer`), raw port I/O, `struct snd_ad1816a` layout from the public header.
- Integration role: the reusable backend consumed by `ad1816a.c`; top-level code only provides resources and optional adjunct devices, while this file defines all codec behavior.
- Risks: busy-wait polling is synchronous and can stall for ~10 ms per access on misbehaving hardware. `snd_ad1816a_interrupt()` always returns `IRQ_HANDLED` once entered and clears interrupt status after callbacks, so spurious/shared-IRQ discrimination is weak. Base count uses `period_bytes / 4 - 1`, so period granularity assumptions are hardware-specific.
- Study notes: `chip->mode` serializes playback/capture/timer opens. PM save/restore snapshots 48 indirect registers into `chip->image[]`. `snd_ad1816a_probe()` only decodes version IDs to coarse hardware enums; unknown versions still proceed as generic AD1816A.

## `sources/bpf-next/sound/isa/ad1848/Makefile`
Purpose: Kbuild fragment for the generic AD1848/AD1847/CS4248 ISA driver module.

- Important symbols: `snd-ad1848-y := ad1848.o` defines the module object list; `obj-$(CONFIG_SND_AD1848) += snd-ad1848.o` wires the module to Kconfig.
- Dependencies: standard ALSA ISA build flow; no extra companion library object in this directory.
- Integration role: produces a single `snd-ad1848` module from `ad1848.c`.
- Risks: minimal; no conditional subcomponents here, so feature split happens in code/Kconfig rather than build composition.
- Study notes: useful as the canonical name mapping between Kconfig symbol `CONFIG_SND_AD1848` and resulting module `snd-ad1848`.

## `sources/bpf-next/sound/isa/ad1848/ad1848.c`
Purpose: generic ISA driver shell for AD1848/AD1847/CS4248-class codecs using the shared `snd_wss` implementation.

- Important symbols: `snd_ad1848_match()` validates required legacy resources; `snd_ad1848_probe()` allocates `snd_card`, calls `snd_wss_create()`, then attaches PCM and mixer; `thinkpad[]` switches hardware mode to `WSS_HW_THINKPAD`.
- Configuration surface: module params `port`, `irq`, `dma1`, and `thinkpad`; no PnP path in this file, only ISA matching via `module_isa_driver`.
- Dependencies: ALSA WSS core (`sound/wss.h`) does most actual codec work; this file is mostly transport/setup glue.
- Integration role: wraps a generic WSS codec instance in a distinct legacy card driver and supplies card naming/power hooks.
- Risks: no timer device is created, unlike several related WSS-based drivers. `card->private_data` is overwritten with `chip`, so suspend/resume assumes no other private payload is needed.
- Study notes: longname formatting differs for ThinkPad mode only by suffix. Suspend/resume delegates through function pointers inside `struct snd_wss`.

## `sources/bpf-next/sound/isa/adlib.c`
Purpose: minimal ISA driver for standalone AdLib FM cards exposing only OPL3/FM functionality.

- Important symbols: `snd_adlib_match()` requires an explicit I/O port; `snd_adlib_probe()` reserves a 4-byte region, creates an `snd_opl3`, adds hwdep access, and registers the card.
- Configuration surface: only `index`, `id`, `enable`, `port`.
- Dependencies: ALSA core plus `sound/opl3.h`; there is no PCM, mixer, IRQ, or DMA handling.
- Integration role: pure FM synthesizer endpoint for cards that are just OPL/AdLib-compatible hardware.
- Risks: probe stores the reserved resource in `card->private_data`, which is unusual but acceptable here because there is no richer card-private state. No explicit detection beyond `snd_opl3_create()`.
- Study notes: `OPL3_HW_AUTO` with `integrated=1` is used, reflecting a very small driver surface compared with codec-based ISA cards.

## `sources/bpf-next/sound/isa/als100.c`
Purpose: ISA PnP driver for Avance Logic ALS007/ALS1x0/ALS200 and DT-019x Sound Blaster–compatible cards.

- Important symbols: `snd_als100_pnpids` maps card IDs to SB hardware variants through `driver_data`; `snd_card_als100_pnp()` activates audio/MPU/OPL logical devices and populates resource arrays; `snd_card_als100_probe()` creates the SB DSP, PCM, mixer, and optional MPU/OPL3.
- Configuration surface: module params for core, MPU, FM ports/IRQs/DMAs. `dma16` is forced to `-1` for `SB_HW_DT019X`.
- Dependencies: Sound Blaster shared layer (`sound/sb.h`), ALSA MPU-401 and OPL3 helpers, PnP core.
- Integration role: front-end that translates PnP resources into `snd_sbdsp_create()` and related SB16-style helpers; optional MIDI/FM are attached after core DSP success.
- Risks: optional PnP devices are released on activation failure, but only after initial request. Driver behavior varies materially by `driver_data`, especially DMA wiring and MPU hardware type. Shared static `dev` index pattern again assumes serialized probing.
- Study notes: suspend/resume only touches mixer/DSP reset, not explicit save/restore of all resources. `MODULE_ALIAS("snd-dt019x")` exposes alternate module lookup for Diamond Tech hardware.

## `sources/bpf-next/sound/isa/azt2320.c`
Purpose: ISA PnP driver for Aztech AZT2320/AZT2316-family cards, combining an SB-side command path with a WSS codec path.

- Important symbols: `snd_card_azt2320_enable_wss()` sends two DSP-like commands to the SB-compatible port to enable WSS/full-duplex mode; `snd_card_azt2320_probe()` then creates a `snd_wss` device at `wss_port` and adds PCM/mixer/timer plus optional MPU/OPL3.
- Configuration surface: separate arrays for SB control port (`port`) and WSS codec port (`wss_port`), plus FM/MPU resources and two DMA channels.
- Dependencies: raw port I/O for the Aztech-specific activation sequence, ALSA WSS/MPU401/OPL3 subsystems, ISA PnP.
- Integration role: bridges card-specific activation to the generic WSS codec backend. Without the enable sequence, the later `snd_wss_create()` would not see a usable codec.
- Risks: `acard->chip` exists in the struct and PM code expects it, but this file never assigns `acard->chip = chip`; suspend/resume dereferences an apparently uninitialized pointer. That is the clearest functional bug visible here.
- Study notes: command send logic uses both loop count and `jiffies` timeout. OPL3 timer is created with IDs `(1,2)`, unlike some peer drivers.

## `sources/bpf-next/sound/isa/cmi8328.c`
Purpose: ISA driver for C-Media CMI8328 cards that combine a configurable control ASIC with a WSS codec, hardwired OPL3, optional MPU-401, and optional gameport.

- Important symbols: `snd_cmi8328_cfg_read()/write()` implement the card’s private configuration register protocol; `snd_cmi8328_probe()` validates the ASIC, auto-selects legacy IRQ/DMA/MPU resources, programs WSS config bits, creates the WSS device, and optionally enables MIDI, OPL3, and joystick.
- Configuration surface: supported base ports are fixed in `cmi8328_ports[]`; other resources can be supplied or auto-found with `snd_legacy_find_free_*`. `gameport[]` is only present when `CONFIG_GAMEPORT` is enabled.
- Dependencies: ALSA WSS, OPL3, MPU401, legacy resource allocators, raw ISA I/O, optional gameport subsystem.
- Integration role: more self-contained than PnP-based peers; it actively configures the card’s jumpers-selected control block, then instantiates standard ALSA subdevices on top.
- Risks: comments stress that the SB-emulation disable bit must remain set or WSS dies; probe enforces this aggressively. Resource auto-selection is constrained to small hard-coded arrays, so unsupported IRQ/DMA combinations fail early. OPL3 and MPU failures are non-fatal, producing partially featured cards.
- Study notes: mixer post-processing renames generic WSS AUX controls to `CD` and `Synth`, which is a useful clue about board wiring. PM save/restore snapshots only the ASIC config bytes plus `wss_cfg`.

## `sources/bpf-next/sound/isa/cmi8330.c`
Purpose: hybrid driver for CMI8330/CMI8329 cards that physically contain both SB16-style playback hardware and AD1848/WSS-style capture hardware, exposed as one logical PCM.

- Important symbols: `struct snd_cmi8330` stores both `snd_wss` and `snd_sb` instances plus per-stream op wrappers; `snd_cmi8330_pcm()` copies PCM ops from each backend and substitutes custom `.open` callbacks that swap `substream->private_data`; `snd_cmi8330_mixer()` registers an extra mixer map over WSS registers.
- Configuration surface: separate SB and WSS port/IRQ/DMA parameters, plus FM and MPU. `PLAYBACK_ON_SB` fixes playback to SB and capture to WSS in this build.
- Dependencies: ALSA WSS, SB16 DSP/mixer helpers, optional PnP, OPL3, MPU401. PnP probing supports both card-level and legacy ISA registration concurrently.
- Integration role: the unusual part is the PCM multiplexing layer that merges two unrelated codec engines into one ALSA PCM interface while still keeping dual mixer exposure.
- Risks: PM resume calls `snd_sbmixer_suspend(acard->sb)` instead of a resume counterpart, which looks like a bug. Driver behavior depends on precise resource consistency between SB and WSS sides; mismatched manual config would likely probe partially then fail. MPU/SPDIF are explicitly incomplete per file comments.
- Study notes: PnP ID layout distinguishes CMI8329 by presence of `A@@0001`. `ENABLE_SB_MIXER` is compiled out, so the visible mixer set is entirely the WSS/extended-mixer path plus optional OPL3/MPU devices.

## `sources/bpf-next/sound/isa/cs423x/Makefile`
Purpose: Kbuild fragment for Cirrus/Crystal ISA codec modules.

- Important symbols: `snd-cs4231-y := cs4231.o`; `snd-cs4236-y := cs4236.o cs4236_lib.o`; `obj-$(CONFIG_SND_CS4231)` and `obj-$(CONFIG_SND_CS4236)` wire module outputs.
- Dependencies: `snd-cs4236` is explicitly split between front-end probe code and `cs4236_lib.c` backend logic.
- Integration role: declares two separate modules, with `cs4236_lib.o` private to `snd-cs4236`.
- Risks: none visible; build structure clearly encodes layering.
- Study notes: module name for `CONFIG_SND_CS4236` is `snd-cs4236`, even though the top-level source uses `DEV_NAME "cs4232+"`.

## `sources/bpf-next/sound/isa/cs423x/cs4231.c`
Purpose: generic ISA driver for CS4231 codecs using the shared WSS infrastructure.

- Important symbols: `snd_cs4231_match()` requires explicit port/IRQ/DMA1; `snd_cs4231_probe()` creates the WSS codec, adds PCM/mixer/timer, and optionally adds MPU-401 at `mpu_port`.
- Configuration surface: `port`, `irq`, `dma1`, optional `dma2`, optional `mpu_port/mpu_irq`.
- Dependencies: ALSA WSS core plus MPU401 helper; no OPL3 handling in this driver.
- Integration role: straight wrapper around `snd_wss_create()` for the plain CS4231 legacy case.
- Risks: `dma2 < 0` is allowed and only affects naming; duplex/format semantics are delegated entirely to `snd_wss`. As with `ad1848.c`, card-private state is just the `snd_wss *`.
- Study notes: module and card naming differ slightly (`DEV_NAME "cs4231"`, `driver "CS4231"`, `shortname = chip->pcm->name`), so userspace identity comes from the codec helper rather than this wrapper.

## `sources/bpf-next/sound/isa/cs423x/cs4236.c`
Purpose: front-end ISA/PnP driver for CS4232/35/36/37/38/39-family cards, including plain ISA, PnP BIOS, and ISA PnP card enumeration paths.

- Important symbols: `snd_cs423x_pnpbiosids` and `snd_cs423x_pnpids` cover a large hardware table; `snd_cs423x_pnp_init_*()` activate WSS/control/MPU logical devices; `snd_cs423x_probe()` calls `snd_cs4236_create()`, then chooses either `snd_cs4236_*` or plain `snd_wss_*` interfaces depending on detected hardware flags.
- Configuration surface: separate `port`, `cport`, `mpu_port`, `fm_port`, `sb_port`, `irq`, `dma1`, `dma2`, plus optional `isapnp[]`. `sb_port` is only reserved, not otherwise driven here.
- Dependencies: `cs4236_lib.c` backend, WSS core, MPU401, OPL3, PnP driver APIs, ISA driver APIs.
- Integration role: resource discovery/orchestration layer that normalizes multiple discovery mechanisms into a single `snd_cs423x_probe()` path.
- Risks: success is possible through ISA or either PnP path, and init returns success if any registration path worked; teardown mirrors that complexity. `sb_port` reservation suggests coexistence concerns with SB-compatible decode space but no active SB functionality. PnP helpers mutate global resource arrays, so manual parameter overrides and PnP-discovered values can interact.
- Study notes: `snd_cs423x_pnpbios_detect()` fabricates the control-device ID by editing character 5 of the primary ID, then scans sibling PnP devices. CS4236B+ detection is deferred to the backend, so this file intentionally accepts a wide range of hardware.

## `sources/bpf-next/sound/isa/cs423x/cs4236_lib.c`
Purpose: CS4235/36B/37B/38B/39 extended-function backend, adding control-port access, alternate sample-rate handling, richer mixers, IEC958 controls, and PM state save/restore on top of the WSS core.

- Important symbols: `snd_cs4236_create()` wraps `snd_wss_create()`, validates the extra control port by comparing version registers, initializes control/extended registers, and installs chip callbacks (`rate_constraint`, `set_playback_format`, `set_capture_format`, suspend/resume). `snd_cs4236_mixer()` adds large hardware-specific control sets.
- PCM/rate handling: custom ratnum table `clocks[]` models the CS4236 clocking scheme; `snd_cs4236_*_format()` uses fast format-change bits plus extended DAC/ADC rate registers rather than plain WSS rate programming.
- Mixer model: many helper macros pack register/bitfield metadata; controls mix three register banks: normal WSS `image[]`, extended `eimage[]`, and control-port `cimage[]`. Separate control arrays exist for CS4235/4239, CS4236+, 3D variants, and IEC958-capable chips.
- Dependencies: WSS internals (`snd_wss_out`, `snd_wss_mce_up/down`, register images), ALSA control/TLV APIs, IEC958 constants from `sound/asoundef.h`, raw I/O on the control port.
- Integration role: this is the feature-heavy half of `snd-cs4236`; `cs4236.c` handles discovery/resources, while this file owns most codec-specific behavior.
- Risks: backend assumes the caller passed a valid `cport` for CS4236+ hardware and hard-fails otherwise. Several register initializations are magic values with hardware-specific comments, especially IEC958 (`C8 = 0x8c`). Control packing in `private_value` is dense and error-prone but conventional for ALSA mixers.
- Study notes: if hardware is not CS4236B-compatible, `snd_cs4236_create()` degrades to a plain `snd_wss_create()` wrapper. `snd_cs4236_pcm()` explicitly clears `SNDRV_PCM_INFO_JOINT_DUPLEX`, which changes duplex semantics relative to generic WSS.

## `sources/bpf-next/sound/isa/es1688/Makefile`
Purpose: Kbuild fragment for ESS ES1688 support.

- Important symbols: `snd-es1688-lib-y := es1688_lib.o`, `snd-es1688-y := es1688.o`; `obj-$(CONFIG_SND_ES1688) += snd-es1688.o snd-es1688-lib.o`; `obj-$(CONFIG_SND_GUSEXTREME) += snd-es1688-lib.o`.
- Dependencies: the low-level library is reusable outside the main ES1688 driver, specifically by `CONFIG_SND_GUSEXTREME`.
- Integration role: separates reusable chip logic from the card wrapper and exposes the library object independently to another module.
- Risks: none visible; the reuse signal is important for ABI/build dependency mapping.
- Study notes: unlike `cs4236_lib.o`, `es1688_lib.o` is listed as its own top-level object when `CONFIG_SND_ES1688` is enabled.

## `sources/bpf-next/sound/isa/es1688/es1688.c`
Purpose: card-level driver for generic ESS ES1688/ES688 AudioDrive boards, supporting both legacy ISA probing and a narrow PnP path for ES968.

- Important symbols: `snd_es1688_legacy_create()` auto-finds IRQ/DMA and optionally iterates candidate ports before calling `snd_es1688_create()`; `snd_es1688_probe()` adds PCM, mixer, optional OPL3, optional MPU401, and registers the card; `snd_es968_pnp_detect()` is a one-card PnP wrapper around the same backend.
- Configuration surface: legacy `port`, `irq`, `dma8`, optional `fm_port`, `mpu_port`, `mpu_irq`, plus `isapnp[]` when PnP is enabled.
- Dependencies: reusable low-level library in `es1688_lib.c`, ALSA OPL3 and MPU401 helpers, legacy free-resource finders, optional ISA PnP card driver APIs.
- Integration role: owns policy around legacy autoprobing versus PnP-first ES968 detection, then delegates chip mechanics to `snd_es1688_create()` and friends.
- Risks: module init registers the PnP driver, checks `snd_es968_pnp_is_probed`, and unregisters if nothing probed before falling back to ISA; that global flag means only one PnP ES968 instance is supported. `fm_port == SNDRV_AUTO_PORT` aliases FM to the base DSP port.
- Study notes: suspend/resume is minimal and only resets the chip on resume. `MODULE_ALIAS("snd_es968")` aligns the generic ES1688 module with the PnP-only ESS0968 variant.

## `sources/bpf-next/sound/isa/es1688/es1688_lib.c`
Purpose: low-level ESS ES1688/688/488 backend implementing DSP/mixer register access, chip probing/reset, PCM DMA engine, interrupt handling, mixer controls, and shared exports.

- Important symbols: `snd_es1688_reset()` performs the ESS-specific reset and enables extended mode; `snd_es1688_probe()` runs the odd enable-sequence reads, fetches chip ID bytes, validates version family, and disables IRQ/DMA before init; `snd_es1688_create()` reserves resources, probes hardware, programs IRQ/DMA/MPU config, and registers a low-level ALSA device.
- PCM path: half-duplex by design. Open callbacks reject concurrent capture/playback; prepare functions fully reprogram chip mode, format, rate, DMA mode, and period counters; `snd_es1688_trigger()` toggles mode value in register `0xb8`; interrupt handler infers direction from `chip->trigger_value`.
- Mixer model: direct mixer-register and extended-register controls via `ES1688_SINGLE/DOUBLE` macros; `snd_es1688_mixer()` registers controls and seeds default mixer state from `snd_es1688_init_table`.
- Dependencies: raw ISA I/O, non-devm `request_region/request_irq/request_dma`, ALSA PCM/control core, ISA DMA helpers. Exports `snd_es1688_create`, `snd_es1688_pcm`, `snd_es1688_mixer`, and `snd_es1688_mixer_write`.
- Integration role: reusable hardware layer consumed by `es1688.c` and other modules named in build rules.
- Risks: cleanup is manual and symmetric, unlike newer devm-based drivers. In `snd_es1688_put_double()`, the right-register write path uses `val1` instead of `val2`, which appears to be a visible bug for controls spanning distinct left/right registers. Probe rejects unknown versions and ES488 explicitly.
- Study notes: clock constraints are expressed as two rational families rather than a simple rate range. `snd_es1688_init()` also configures joystick/MPU/OPL3 routing via mixer register `0x40`, so feature enablement is partly encoded in chip init, not just adjunct device creation.
