## `sources/bpf-next/sound/isa/sb/sb16.c`
Purpose: top-level ALSA ISA/PnP card driver for SB16-family boards, with conditional AWE/EMU8000 support via `SNDRV_SBAWE` and `SNDRV_SBAWE_EMU8000`.

Important symbols/config:
- Module params define per-card resource selection: `port`, `mpu_port`, `fm_port`, `irq`, `dma8`, `dma16`, `mic_agc`, optional `csp`, optional `awe_port`, `seq_ports`, and `isapnp`.
- `struct snd_card_sb16` stores card-private state: FM resource reservation, `struct snd_sb *chip`, and PnP device handles.
- `snd_sb16_pnpids[]` maps many Creative PnP IDs; `DRIVER_NAME`/`DEV_NAME` switch between `sb16` and `sbawe`.
- `snd_sb16_probe()` assembles subdevices: DSP/PCM, MPU-401 UART, OPL3 hwdep, mixer, optional CSP, optional EMU8000, then registers the card.

Dependencies/integration:
- Relies on `snd_sbdsp_create`, `snd_sb16dsp_configure`, `snd_sb16dsp_pcm`, `snd_sbmixer_new`, `snd_sb_csp_new`, `snd_emu8000_new`, `snd_opl3_create`, `snd_mpu401_uart_new`.
- ISA path auto-finds IRQ/DMA/port using legacy helpers; PnP path reads fully assigned resources from firmware tables.
- PM hooks only save/restore mixer/DSP state; no custom re-probe logic.

Risks/study notes:
- The PnP detect path increments a static `dev`; probe ordering matters and failures can strand a slot.
- Long card naming uses repeated `sprintf` appends into `card->longname`; normal ALSA pattern, but worth noting for bounds awareness.
- FM port blocking at `0x388` is used only for legacy conflict avoidance; OPL creation may still fail and is non-fatal.
- AWE build is a textual include variant (`sbawe.c`); behavior differences come mostly from preprocessor conditionals here.

## `sources/bpf-next/sound/isa/sb/sb16_csp.c`
Purpose: implements SB16ASP/AWE32 CSP support: hwdep device, microcode loading, auto-firmware codec loading, CSP runtime control, QSound controls, and `/proc` reporting.

Important symbols/config:
- RIFF/CSP parsing is driven by `riff_header`, `desc_header`, and magic constants like `RIFF_HEADER`, `FUNC_HEADER`, `INIT_HEADER`, `MAIN_HEADER`.
- `snd_sb_csp_new()` creates `SNDRV_HWDEP_IFACE_SB16CSP`, fills `snd_sb_csp` ops (`csp_use`, `csp_autoload`, `csp_start`, etc.), and sets open/ioctl/release handlers.
- User ABI is centered on `SNDRV_SB_CSP_IOCTL_*` in `snd_sb_csp_ioctl()`.
- Firmware-backed autoload uses `MODULE_FIRMWARE(...)` and `snd_sb_csp_firmware_load()` with cached `p->csp_programs[]`.

Dependencies/integration:
- Talks directly to SB DSP/CSP registers via `snd_sbdsp_command`, `snd_sbdsp_get_byte`, mixer helpers, and chip locks.
- Exported entrypoint `snd_sb_csp_new` is consumed by `sb16.c`; runtime hooks are consumed by `sb16_main.c`.
- QSound adds ALSA mixer controls dynamically with `snd_ctl_add`.

Risks/study notes:
- RIFF parser walks user-provided lengths with pointer arithmetic; it validates key headers but is still complex boundary-sensitive code.
- `snd_sb_csp_use()`/`unuse()` implement exclusive access with a plain usage counter; correctness depends on balanced callers.
- Several hardware command values are undocumented magic (`0xfc`, `0xc0`, `0x70`, parameter IDs), so behavior is hardware-knowledge-heavy and brittle.
- QSound state is partially interrupt-updated (`snd_sb_csp_qsound_transfer`), so lock discipline (`q_lock`, `reg_lock`) is important to follow.

## `sources/bpf-next/sound/isa/sb/sb16_main.c`
Purpose: low-level SB16 PCM engine: open/prepare/trigger/pointer ops, dual-DMA allocation policy, interrupt handler, and optional CSP integration for encoded formats/QSound.

Important symbols/config:
- `snd_sb16_csp_*` helpers are compiled only under `CONFIG_SND_SB16_CSP`; they opportunistically acquire/start CSP during PCM prepare/open.
- `snd_sb16_setup_rate()` programs both input/output sample-rate registers unless `SB_RATE_LOCK` is active.
- Playback/capture ops select 8-bit vs 16-bit DMA paths from `chip->mode`, program ISA DMA via `snd_dma_program`, and issue DSP auto-init commands (`SB_DSP4_OUT16_AI`, `SB_DSP4_IN8_AI`, etc.).
- Mixer control `"16-bit DMA Allocation"` is implemented by `snd_sb16_dma_control_*` to pin the scarce 16-bit DMA to playback or capture.

Dependencies/integration:
- Exported functions `snd_sb16dsp_pcm`, `snd_sb16dsp_get_pcm_ops`, `snd_sb16dsp_configure`, `snd_sb16dsp_interrupt` are reused by the top-level driver.
- Uses common `struct snd_sb` state from `sb_common.c` and mixer register helpers from `sb_mixer.c`.
- Interrupt handler fan-outs to PCM period elapsed, CSP QSound updates, MIDI callback, and DSP ACKs.

Risks/study notes:
- Full-duplex behavior is constrained by SB16 hardware; the comments explain why mode ownership and DMA assignment are awkward.
- Stop-trigger paths re-enable the opposite DMA stream on some DSP4 revisions as a hardware workaround; this is subtle and easy to regress.
- `chip->mode` is a dense bitfield driving almost every decision; understanding mode transitions is prerequisite to changing this file safely.
- CSP only augments supported formats when 16-bit DMA path is available; there is implicit coupling between codec support and DMA mode.

## `sources/bpf-next/sound/isa/sb/sb8.c`
Purpose: top-level ALSA driver for SB1.x/SB2.x/SB Pro ISA boards and compatibles.

Important symbols/config:
- Module params are simpler than SB16: `port`, `irq`, `dma8`, plus `index/id/enable`.
- `struct snd_sb8` holds FM reservation and `struct snd_sb *chip`.
- `snd_sb8_interrupt()` dispatches to PCM or MIDI interrupt handler depending on `chip->open & SB_OPEN_PCM`.
- `snd_sb8_probe()` creates the SB DSP instance, rejects detected SB16-class hardware, then wires PCM, mixer, OPL, MIDI, and registers the card.

Dependencies/integration:
- Uses `snd_sbdsp_create`, `snd_sb8dsp_pcm`, `snd_sbmixer_new`, `snd_opl3_create`, `snd_sb8dsp_midi`.
- Auto-probes legacy base ports if `port` is auto, but requires explicit IRQ and DMA.
- PM only resets DSP and restores mixer state.

Risks/study notes:
- Probe will deliberately fail on newer chips and suggests other drivers; that compatibility split is enforced at runtime, not Kconfig.
- FM port `0x388` is always reserved to avoid conflicts even if OPL creation later fails.
- Shared interrupt dispatch is mode-based rather than status-based, so correct `chip->open` bookkeeping matters.

## `sources/bpf-next/sound/isa/sb/sb8_main.c`
Purpose: low-level PCM engine for 8-bit SB hardware and Jazz16 variants, including rate/channel constraints, DSP programming, DMA control, and PCM interrupt handling.

Important symbols/config:
- Clock model is encoded via `SB8_CLOCK`, `snd_ratnum clock`, and hw rules `snd_sb8_hw_constraint_rate_channels()` / `snd_sb8_hw_constraint_channels_rate()`.
- `snd_sb8_playback_prepare()` and `snd_sb8_capture_prepare()` choose DSP command families by hardware generation (`SB_HW_10`, `SB_HW_20`, `SB_HW_201`, `SB_HW_PRO`, `SB_HW_JAZZ16`) and stereo/high-speed rules.
- Mono/stereo filter and mixer side effects are handled directly around high-speed stereo mode.
- `snd_sb8_open()` mutates runtime capabilities based on chip type, DMA width, and special Jazz16/Pro behavior.

Dependencies/integration:
- Exported `snd_sb8dsp_pcm` and `snd_sb8dsp_interrupt` are called by `sb8.c`.
- Uses common DSP primitives from `sb_common.c`.
- MIDI support is separate in `sb8_midi.c`, but this file shares `chip->open`/`chip->mode` state with it.

Risks/study notes:
- `chip->force_mode16` is reused as temporary storage for saved filter register values in stereo paths; that dual use is non-obvious.
- Several paths busy-program the DSP while holding spinlocks and assume hardware responsiveness.
- Interrupt handler switches on exact `chip->mode`; mixed or unexpected bit combinations would be fragile.
- Comment explicitly says maintainers lacked direct access to old SB8 cards, so code quality likely reflects limited hardware validation.

## `sources/bpf-next/sound/isa/sb/sb8_midi.c`
Purpose: rawmidi support for legacy SB DSP MIDI/UART modes, including timer-driven output for chips without full duplex UART behavior.

Important symbols/config:
- `snd_sb8dsp_midi_interrupt()` drains up to 64 input bytes and delivers them when `SB_OPEN_MIDI_INPUT_TRIGGER` is set.
- Separate open/close/trigger handlers manage input and output substreams and reuse `chip->open` as the concurrency gate.
- Output path uses `snd_sb8dsp_midi_output_write()` plus `midi_timer` to poll transmit readiness and push bytes.
- Duplex support is exposed only for `hardware >= SB_HW_20`.

Dependencies/integration:
- `snd_sb8dsp_midi()` creates the ALSA rawmidi device and is called from `sb8.c`.
- Uses DSP reset/command helpers from common SB code and timer helpers from the kernel.
- Shares the card IRQ with PCM; top-level dispatcher in `sb8.c` decides which interrupt routine runs.

Risks/study notes:
- Output uses polling/timer scheduling rather than interrupt-driven TX; latency and CPU behavior are hardware-dependent.
- Open-state validation is encoded as bitmask exceptions (`valid_open_flags`); subtle mistakes there would allow conflicting modes.
- For pre-2.0 hardware, enabling/disabling input trigger sends the same DSP command both ways, reflecting quirky hardware semantics.

## `sources/bpf-next/sound/isa/sb/sb_common.c`
Purpose: shared Sound Blaster low-level DSP creation and primitive I/O helpers used across SB8/SB16-family drivers.

Important symbols/config:
- `snd_sbdsp_command()`, `snd_sbdsp_get_byte()`, and `snd_sbdsp_reset()` are the basic register-level primitives with busy-loop timeouts.
- `snd_sbdsp_probe()` identifies hardware generation from DSP version and sets `chip->hardware`, `chip->name`, `chip->version`.
- `snd_sbdsp_create()` allocates `struct snd_sb`, initializes locks, requests IRQ/DMA/IO resources, probes hardware, and returns the fully initialized chip object.

Dependencies/integration:
- All higher-level SB drivers rely on this file for lifecycle and DSP access.
- Exports mixer helpers implemented in `sb_mixer.c`, making this module the common ABI surface for the SB family.
- Handles special cases for `SB_HW_ALS4000`, `SB_HW_ALS100`, `SB_HW_CS5530`, `SB_HW_JAZZ16`.

Risks/study notes:
- DSP command/get-byte functions spin for up to `BUSY_LOOPS`; failures show as debug logs, so hangs may manifest as long stalls rather than explicit errors.
- Resource policy differs by hardware: ALS4000 skips standard IO resource allocation, and DMA16 is rejected unless it matches expected channel ranges.
- Hardware autodetection is version-major based; unsupported future/odd clones fall out as `-ENODEV`.

## `sources/bpf-next/sound/isa/sb/sb_mixer.c`
Purpose: shared mixer register I/O plus ALSA control construction for multiple SB-family mixer chips and clones, including suspend/resume register save sets.

Important symbols/config:
- `snd_sbmixer_write()` / `snd_sbmixer_read()` wrap mixer addr/data ports with short delays.
- Generic control handlers implement single-value, double-value, SB16 input-route, SB Pro mux, DT019x capture source, and ALS4000 mono route semantics.
- Static control tables (`snd_sb20_controls`, `snd_sbpro_controls`, `snd_sb16_controls`, `snd_dt019x_controls`, `snd_als4000_controls`) encode the mixer topology.
- `snd_sbmixer_new()` selects control/init tables by `chip->hardware`; PM save sets are likewise hardware-specific.

Dependencies/integration:
- Called from both `sb8.c` and `sb16.c`; suspend/resume hooks are used by all SB-family PM handlers.
- Depends on macros/types from `sound/sb.h` such as `SB_SINGLE`, `SB_DOUBLE`, `SB16_INPUT_SW`, and register constants.

Risks/study notes:
- ALS4000 initialization calls `snd_sbmixer_init()` twice, effectively layering generic SB16 controls and ALS4000-specific ones; that is intentional but easy to misread.
- The control tables encode bitfields compactly in `private_value`; extending them requires care with shift/mask packing.
- Some comments flag incomplete hardware understanding, especially ALS4000 3D controls and DT019x synth/main capture aliasing.

## `sources/bpf-next/sound/isa/sb/sbawe.c`
Purpose: thin build variant that turns `sb16.c` into the Sound Blaster AWE driver.

Important symbols/config:
- Defines `SNDRV_SBAWE` before including `sb16.c`.
- All AWE-specific behavior is therefore preprocessor-selected inside `sb16.c`, notably description text, PnP IDs, EMU8000 enablement, and driver/module naming.

Dependencies/integration:
- No standalone logic; entirely depends on `sb16.c`.
- This is a classic “compile the same source twice with different feature defines” pattern.

Risks/study notes:
- Any edit to `sb16.c` must be reviewed for both plain SB16 and AWE expansion paths.
- Since this is textual inclusion, symbol visibility and conditional compilation can be harder to reason about than separate files.

## `sources/bpf-next/sound/isa/sc6000.c`
Purpose: ISA driver for Gallant SC-6000/6600/7000 cards, combining a proprietary SB-like DSP control block with a WSS codec, optional MPU-401, OPL3, and joystick routing.

Important symbols/config:
- Module params cover SB-side base `port`, WSS `mss_port`, MPU `mpu_port/mpu_irq`, codec `irq/dma`, and `joystick`.
- `struct snd_sc6000` stores mapped IO bases, WSS chip pointer, encoded config bytes, raw hardware config bytes, and `old_dsp` detection.
- Large set of private DSP commands (`WRITE_MDIRQ_CFG`, `DSP_INIT_MSS`, etc.) drive board programming.
- `sc6000_prepare_board()`, `sc6000_init_board()`, and `sc6000_program_board()` are the key bring-up sequence.

Dependencies/integration:
- Uses `snd_wss_create/pcm/mixer`, `snd_opl3_create`, and optional `snd_mpu401_uart_new`.
- Resource auto-selection only helps IRQ/DMA; base ports must be specified and validated.
- Private free hook resets board config back to zero via `sc6000_setup_board()`.

Risks/study notes:
- The author explicitly lacked documentation; much behavior is inferred from OSS, so magic-command sequencing is the core maintenance hazard.
- DSP read/write paths are polling-based with large loop counts and mixed `-EIO`/`-EBUSY` semantics.
- WSS mode is enabled by writing to both the proprietary DSP and the mapped MSS port; integration bugs can leave half-configured hardware.
- Mixer renaming (`Aux` -> `FM`/`CD`) is cosmetic but important to user-facing ALSA control layout.

## `sources/bpf-next/sound/isa/sscape.c`
Purpose: low-level driver for Ensoniq SoundScape ISA/PnP boards, combining board-control logic, AD1845/WSS codec setup, optional MPU-401, and firmware upload for the on-board processor.

Important symbols/config:
- Module params specify host `port`, codec `wss_port`, IRQs, two DMA channels, and joystick.
- `struct soundscape` persists resolved resources, board type (`MEDIA_FX`, `SSCAPE`, `SSCAPE_PNP`, `SSCAPE_VIVO`), chip pointer, MIDI state, and device pointer.
- Board control is split between host-mode I/O, GA register access (`GA_*`), DMA upload helpers, and firmware upload helpers (`sscape_upload_bootblock`, `sscape_upload_microcode`).
- `MODULE_FIRMWARE` declares bootblock and several `sndscape.coN` images.

Dependencies/integration:
- Creates codec side with `snd_wss_create/pcm/mixer/timer`; MIDI side with `snd_mpu401_uart_new` after firmware upload.
- ISA and PnP frontends both funnel into `create_sscape()`.
- PM resume reconfigures the board and reloads MIDI firmware if it had been enabled.

Risks/study notes:
- Firmware upload is essential for MIDI but not for basic codec detection; the driver has a split-brain architecture between WSS codec and SoundScape processor.
- Many helpers are explicitly “unsafe” and require external spinlock coverage; lock boundaries are central to correctness.
- Detection and configuration rely on undocumented magic values and port tests inherited from OSS.
- `dma2` is only required/used on some paths; understanding when AD1845 runs in single-DMA vs dual-DMA mode matters.

## `sources/bpf-next/sound/isa/wavefront/Makefile`
Purpose: Kbuild fragment for the ISA Wavefront driver.

Important symbols/config:
- Builds `snd-wavefront` from `wavefront.o`, `wavefront_fx.o`, `wavefront_synth.o`, and `wavefront_midi.o`.
- Exposes the module when `CONFIG_SND_WAVEFRONT` is enabled.

Dependencies/integration:
- This is the aggregation point showing the card driver is split across card-level logic, FX processor support, synth support, and MIDI support.

Risks/study notes:
- `wavefront_synth.o` is referenced but not part of the provided subset, so visible integration here is only partial.

## `sources/bpf-next/sound/isa/wavefront/wavefront.c`
Purpose: top-level ALSA driver for Turtle Beach WaveFront-family ISA/PnP boards (Maui, Tropez, Tropez+), combining CS4232/WSS PCM, OPL3, ICS2115 synth/MIDI, and optional FX processor.

Important symbols/config:
- Module params expose separate resources for CS4232 PCM, CS4232 MPU-401, ICS2115 synth, FM, DMA1/2, and whether to use the CS4232 MIDI interface.
- PnP setup in `snd_wavefront_pnp()` maps multiple logical devices: WSS, optional MPU, and synth.
- `snd_wavefront_probe()` creates WSS PCM/timer/mixer, optional OPL3 hwdep, reserves ICS2115 resources/IRQ, creates WaveFront synth hwdep, optional CS4232 MPU, internal/external ICS2115 rawmidi devices, and optional FX hwdep.
- `snd_wavefront_ics2115_interrupt()` multiplexes ICS2115 IRQs between MIDI and internal synth handling.

Dependencies/integration:
- Heavily depends on functions/types from `sound/snd_wavefront.h`, including `snd_wavefront_detect/start`, MIDI helpers, internal interrupt handler, and FX start.
- Uses standard ALSA WSS, OPL3, and MPU-401 components.
- PnP/ISA frontends share a common `snd_wavefront_probe()`.

Risks/study notes:
- The file assumes several behaviors from unseen `wavefront_synth` code; visible IRQ routing depends on `interrupts_are_midi`.
- PnP detection treats failed PnP config as soft if manual `cs4232_pcm_port` was already supplied.
- Longname assembly is incremental and includes PCM, optional MPU, and synth resources; useful for quick runtime inspection.

## `sources/bpf-next/sound/isa/wavefront/wavefront_fx.c`
Purpose: hwdep support for the Tropez+ Yamaha YSS225 FX processor, including register-sequence firmware initialization and a small ioctl API for mute/memory writes.

Important symbols/config:
- Low-level status/control uses `dev->fx_status`, `fx_op`, `fx_lcr`, `fx_dsp_page`, `fx_dsp_addr`, `fx_dsp_msb`, `fx_dsp_lsb`.
- `wavefront_fx_idle()` polls for idle, `wavefront_fx_mute()` toggles mute, and `wavefront_fx_memset()` writes one or many DSP words.
- `snd_wavefront_fx_ioctl()` consumes `wavefront_fx_info` requests like `WFFX_MUTE` and `WFFX_MEMSET`.
- Startup firmware is `yamaha/yss225_registers.bin`, interpreted as address/value pairs plus `WAIT_IDLE` markers.

Dependencies/integration:
- `snd_wavefront_new_fx()` in `wavefront.c` creates the hwdep device and uses `snd_wavefront_fx_start()`.
- Uses `request_firmware()` and direct port I/O; no ALSA PCM/control layer beyond hwdep.

Risks/study notes:
- Firmware parser trusts a very compact binary encoding; invalid addresses abort initialization.
- The ioctl path supports direct user-driven DSP memory writes, so argument validation matters; it bounds page/address/count but otherwise writes raw values.
- Several functions return `-1` instead of kernel errno-style negatives, reflecting older code style.

## `sources/bpf-next/sound/isa/wavefront/wavefront_midi.c`
Purpose: low-level MIDI driver for the ICS2115 UART-like interface, including “Virtual MIDI” multiplexing between internal synth and external MIDI buses.

Important symbols/config:
- Core state lives in `snd_wavefront_midi_t`: per-MPU substreams/mode bits, timer, virtual-mode flags, and selected input/output MPU.
- `snd_wavefront_midi_output_write()` is the main scheduler: it drains one bus, emits switch bytes (`WF_INTERNAL_SWITCH` / `WF_EXTERNAL_SWITCH`) if needed, then services the other.
- Open/close/trigger handlers update per-bus mode bits (`MPU401_MODE_*`) and substream pointers.
- `snd_wavefront_midi_start()` puts the hardware into UART mode, enables synth routing, toggles virtual MIDI off/on, and marks interrupts as MIDI-owned.

Dependencies/integration:
- Called from `wavefront.c` via `snd_wavefront_new_midi()` and IRQ dispatch.
- Relies on WaveFront command helpers/constants from `sound/snd_wavefront.h`, especially `snd_wavefront_cmd`, `WFC_VMIDI_ON/OFF`, `WFC_MISYNTH_ON`.
- Uses rawmidi timer-based output rather than interrupt-driven TX completion.

Risks/study notes:
- Several paths use large busy loops with comments admitting “no hard timing loops allowed”; this is latency-sensitive legacy code.
- Virtual MIDI routing is stateful and byte-stream encoded, so dropped switch bytes can misattribute traffic to the wrong bus.
- In the MIDI interrupt handler, the `WF_INTERNAL_SWITCH` case assigns `substream = midi->substream_output[internal_mpu]`; given surrounding logic, that line is worth extra scrutiny during review.
- Timer lifecycle is reference-count-like via `istimer`; output trigger correctness depends on balanced increments/decrements.
