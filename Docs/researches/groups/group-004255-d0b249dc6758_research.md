## `sources/bpf-next/sound/pci/oxygen/xonar_wm87x6.c`
- Purpose: board-specific Oxygen/CMI8788 driver glue for Xonar DS/DSX and Xonar HDAV1.3 Slim, covering WM8776/WM8766 codec programming, GPIO routing, jack detection, ALSA mixer controls, suspend/resume, and model selection.
- Important symbols:
  - `struct xonar_wm87x6`: per-card cached codec register state, jack object, HDMI state, and control pointers used for notification/inactive-state toggling.
  - `wm8776_write*` / `wm8766_write*`: bus-specific register writes plus software cache maintenance; SPI is used on DS, I2C on Slim.
  - `xonar_ds_init`, `xonar_hdav_slim_init`, cleanup/suspend/resume hooks: model lifecycle entry points wired into `oxygen_model`.
  - `ds_controls`, `hdav_slim_controls`, `lc_controls`: ALSA control tables for headphone/input/ADC filter and limiter/ALC features.
  - `model_xonar_ds`, `model_xonar_hdav_slim`, `get_xonar_wm87x6_model()`: exported model descriptors and PCI subdevice dispatch.
- Dependencies/integration:
  - Relies on Oxygen core services from `xonar.h` and chip I/O helpers such as `oxygen_write_spi`, `oxygen_write_i2c`, GPIO accessors, and `xonar_hdmi_*`.
  - Uses codec register definitions from `wm8776.h` and `wm8766.h`.
  - Integrates with ALSA mixer/jack/info infrastructure via `snd_ctl_*`, `snd_jack_*`, `snd_component_add`.
- Risks:
  - `set_wm87x6_dac_params()` is empty, so playback hw_params do not tune codec rate/format beyond fixed model defaults.
  - `update_wm8776_volume()` compares the right-channel target against `WM8776_DACLVOL` in one branch; that looks asymmetric and worth verifying as a typo or intentional cache/layout assumption.
  - Many controls encode behavior in `private_value` bitfields; maintenance is brittle without careful field mapping.
  - DS jack handling mutates GPIO routing and WM8766 mute state under GPIO interrupt flow; regressions here affect auto-speaker/headphone switching.
- Study notes:
  - The file uses software register shadows aggressively to avoid redundant bus writes and to reconstruct device state after suspend.
  - Limiter/ALC controls are dynamically activated/inactivated based on `WM8776_ALCCTRL1/2`, not merely hidden in userspace.
  - DS is the more complex variant: dual codecs, GPIO jack detect, and center/LFE remix support through WM8766 phase-routing fields.

## `sources/bpf-next/sound/pci/pcxhr/Makefile`
- Purpose: builds the `snd-pcxhr` ALSA PCI driver from five compilation units.
- Important symbols/configuration:
  - `snd-pcxhr-y := pcxhr.o pcxhr_hwdep.o pcxhr_mixer.o pcxhr_core.o pcxhr_mix22.o`
  - `obj-$(CONFIG_SND_PCXHR) += snd-pcxhr.o`
- Dependencies/integration:
  - Kbuild aggregates generic driver logic, firmware/hwdep setup, mixer logic, low-level DSP transport, and HR22 stereo-board support.
- Risks:
  - No per-object conditional split; HR22-specific code is always linked into the module.
- Study notes:
  - File list is a quick map of subsystem boundaries: probe/PCM (`pcxhr.c`), firmware (`pcxhr_hwdep.c`), transport/IRQ (`pcxhr_core.c`), generic mixer (`pcxhr_mixer.c`), HR22 mixer/hardware (`pcxhr_mix22.c`).

## `sources/bpf-next/sound/pci/pcxhr/pcxhr.c`
- Purpose: top-level PCI/ALSA driver entry for Digigram PCXHR-family cards: PCI ID matching, board parameter selection, PCM ops, clock management, stream trigger flow, proc hooks, and probe/remove.
- Important symbols:
  - `pcxhr_ids[]` and `pcxhr_board_params[]`: product matrix mapping PCI IDs to board names, chip counts, firmware set, and DSP firmware number.
  - `pcxhr_pll_freq_register()`, `pcxhr_get_clock_reg()`, `pcxhr_set_clock()`: internal/external clock programming and DSP timer resync logic.
  - PCM callbacks: `pcxhr_open`, `pcxhr_hw_params`, `pcxhr_prepare`, `pcxhr_trigger`, `pcxhr_stream_pointer`.
  - Stream helpers: `pcxhr_set_stream_state`, `pcxhr_set_format`, `pcxhr_update_r_buffer`, `pcxhr_start_linked_stream`.
  - PCI lifecycle: `pcxhr_probe`, `pcxhr_remove`, `pcxhr_create`, `pcxhr_free`.
- Dependencies/integration:
  - Depends on `pcxhr_core.*` for RMH/DSP messaging, pipe control, interrupts.
  - Depends on `pcxhr_hwdep.*` for firmware download and board bring-up.
  - Depends on `pcxhr_mixer.*` and `pcxhr_mix22.*` for mixer and HR22-specific clock/GPIO helpers.
  - Exposes ALSA PCM devices with managed DMA buffers and procfs diagnostics.
- Risks:
  - `snd_card_register()` is called in `pcxhr_probe()` before firmware setup, and cards are registered again in `pcxhr_dsp_load()` after PCM/mixer creation; this double-registration path should be verified.
  - `pcxhr_start_linked_stream()` ignores intermediate errors while continuing later loops, so the final state may be partially started.
  - The driver serializes setup via mutexes, not spinlocks; threaded IRQ design must remain consistent with message paths to avoid lock inversions.
  - External clock selection can make open fail with `-EBUSY` if clock detection returns zero; behavior depends tightly on DSP readiness.
- Study notes:
  - One manager (`pcxhr_mgr`) can front multiple ALSA cards, each representing a PCM slice of the hardware.
  - Playback uses one pipe per chip with four playback streams; capture can be stereo or split mono depending on module parameter and board type.
  - DSP timer granularity is central: pointer updates and linked-start synchronization are built around mailbox timestamp increments.

## `sources/bpf-next/sound/pci/pcxhr/pcxhr.h`
- Purpose: shared public driver header defining the manager/card/stream/pipe state carried across the PCXHR source files.
- Important symbols:
  - Version constants: `PCXHR_DRIVER_VERSION`, `PCXHR_DRIVER_VERSION_STRING`.
  - Limits: `PCXHR_MAX_CARDS`, `PCXHR_PLAYBACK_STREAMS`, granularity constants.
  - `enum pcxhr_clock_type`: unified clock-source enum for generic boards and HR22.
  - `struct pcxhr_mgr`: global device-manager state, firmware/DSP state, locks, clock/timer/error tracking, host DMA buffer, board capability flags.
  - `struct pcxhr_stream`, `struct pcxhr_pipe`, `struct snd_pcxhr`: ALSA-facing runtime state and cached mixer settings.
- Dependencies/integration:
  - Included by all PCXHR implementation units; ties ALSA objects to low-level transport and mixer state.
  - Carries capability bits populated during probe/firmware init and later consumed by mixer/clock code.
- Risks:
  - Many behavior flags are packed as bitfields and ad hoc integers; call sites must preserve invariant relationships such as `mgr->capture_chips`, `mgr->mono_capture`, `nb_streams_capt`.
  - Cached mixer state in `struct snd_pcxhr` is source of truth for many hardware writes; missing initialization or partial rollback would desynchronize userspace-visible values from hardware.
- Study notes:
  - `snd_pcxhr` is per ALSA card, while `pcxhr_mgr` is per physical board complex.
  - The header is also the best summary of what the driver considers mutable runtime state: clocking, timers, async error counters, GPIO-ish HR22 register shadows.

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_core.c`
- Purpose: low-level DSP/PLX transport layer implementing register access, firmware transfer primitives, RMH message protocol, pipe start/stop sequencing, and IRQ/threaded-IRQ handling.
- Important symbols:
  - Register maps/macros: `PCXHR_PLX_*`, `PCXHR_DSP_*`, `PCXHR_INPB/OUTPB/INPL/OUTPL`.
  - Transport helpers: `pcxhr_check_reg_bit()`, `pcxhr_send_it_dsp()`, `pcxhr_download_dsp()`.
  - Firmware-stage helpers: `pcxhr_reset_xilinx_com`, `pcxhr_reset_dsp`, `pcxhr_load_*_binary`.
  - RMH machinery: `pcxhr_cmd_info`, `pcxhr_dsp_cmds[]`, `pcxhr_init_rmh()`, `pcxhr_send_msg()`, `pcxhr_set_pipe_cmd_params()`.
  - Pipe/IRQ runtime: `pcxhr_set_pipe_state()`, `pcxhr_write_io_num_reg_cont()`, `pcxhr_interrupt()`, `pcxhr_threaded_irq()`, `pcxhr_update_timer_pos()`.
- Dependencies/integration:
  - Hardware-facing implementation consumed by probe, firmware loader, PCM start/stop, mixer updates, and procfs diagnostics.
  - Uses `pcxhr_mgr->prmh` as shared scratch storage for threaded IRQ async-event processing.
- Risks:
  - Timing-sensitive polling/handshake loops (`pcxhr_check_reg_bit`, pipe start retries, DSP boot delays) are hardware-specific and failure-prone on marginal devices.
  - `pcxhr_send_msg_nolock()` mixes control-path and IRQ-related hardware state; misuse outside `msg_lock`-protected contexts would corrupt RMH transactions.
  - `pcxhr_update_timer_pos()` unlocks and re-locks `mgr->lock` around `snd_pcm_period_elapsed()`, so callers must tolerate state changes across the callback.
  - `pcxhr_read_rmh_status()` truncates long statuses to the caller buffer size after reading; consumers must not assume full async payload retention.
- Study notes:
  - The driver speaks a mailbox/RMH DSP protocol, not MMIO ring descriptors.
  - Pipe start is two-phase: precheck with `CMD_CAN_START_PIPE`, toggle via `CMD_CONF_PIPE`, then explicit synchronous verification via `MBOX2`.
  - Interrupt top half only acknowledges and snapshots cause bits; heavy work, timer-position updates, and async message reads happen in the threaded handler.

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_core.h`
- Purpose: exported low-level interface and protocol constants for DSP messaging, IO register selection, codec SPI register identifiers, and interrupt entry points.
- Important symbols:
  - Firmware-stage API declarations: `pcxhr_reset_*`, `pcxhr_load_*_binary`.
  - RMH definitions: `struct pcxhr_rmh`, `CMD_*` enum, `PCXHR_SIZE_MAX_*`.
  - Field masks: `MASK_DSP_WORD`, `MASK_FIRST_FIELD`, `FIELD_SIZE`, `DSP_EXT_CMD_SET`.
  - IO-number register selectors and status-register constants used across clock, mixer, and proc logic.
  - Codec-address constants for CS8416/CS8420/CS4271 and chip-select signatures.
- Dependencies/integration:
  - Shared by generic driver, firmware loader, mixer logic, and HR22 support where generic DSP protocol still applies.
- Risks:
  - This header encodes protocol ABI with the DSP firmware; changing values here would silently break command framing.
  - `DSP_EXT_CMD_SET(x)` gates alternative command layouts by DSP version threshold; mixed-version testing matters.
- Study notes:
  - The command enum plus `pcxhr_dsp_cmds[]` in `pcxhr_core.c` form the effective firmware command table.
  - IO register constants are not normal CPU register offsets; they are logical selectors sent through `CMD_ACCESS_IO_*`.

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_hwdep.c`
- Purpose: firmware-loading and post-firmware hardware bring-up path, including DSP capability checks, board reset, pipe allocation, PCM/mixer creation, and firmware-file sequencing.
- Important symbols:
  - `pcxhr_init_board()`: enables DSP IRQs, validates `CMD_SUPPORTED` capabilities, requests DSP version, then dispatches to generic or HR22 sub-init.
  - `pcxhr_sub_init()`: generic-board post-firmware setup, detecting analog daughterboard and unmuting I/O.
  - `pcxhr_reset_board()`: orderly mute/reset path keyed off which firmware stages were loaded.
  - Pipe management: `pcxhr_dsp_allocate_pipe()`, `pcxhr_config_pipes()`, `pcxhr_start_pipes()`.
  - Firmware orchestration: `pcxhr_dsp_load()` and `pcxhr_setup_firmware()` with `fw_files` matrix and `MODULE_FIRMWARE()` declarations.
- Dependencies/integration:
  - Uses `pcxhr_core` for actual transfer and RMH messaging.
  - Calls into `pcxhr_mix22` or generic init depending on `mgr->is_hr_stereo`.
  - Creates PCM devices and mixers only after the final DSP image is running.
- Risks:
  - Firmware sequencing is strict and positional: indexes `0..4` are semantic stages, not just filenames.
  - `pcxhr_reset_board()` partially rewrites `mgr->dsp_loaded` when resetting Xilinx communication; readers must understand that this is stateful teardown, not just cleanup.
  - Pipe allocation assumes board layout `i*2(+j)` for first audio indices; changes to chip topology would require coordinated protocol updates.
- Study notes:
  - Despite the file name, this is effectively the board bootloader/orchestrator, not a userspace hwdep interface implementation.
  - The firmware sets distinguish multiple hardware families mostly by Xilinx and boot/main DSP image selection.

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_hwdep.h`
- Purpose: small header exporting firmware-stage indices and setup/reset entry points.
- Important symbols:
  - `PCXHR_FIRMWARE_*_INDEX` constants define the ordered firmware pipeline: internal xilinx, communication xilinx, DSP EEPROM, DSP boot, DSP main.
  - `pcxhr_setup_firmware()`, `pcxhr_reset_board()`.
- Dependencies/integration:
  - Included by top-level driver and mixer/probe code to coordinate firmware state and resets.
- Risks:
  - Index constants are baked into `pcxhr_setup_firmware()` loops and `mgr->dsp_loaded` bit assignments.
- Study notes:
  - This file is the clearest compact description of the multi-stage boot process.

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_mix22.c`
- Purpose: HR22/stereo-board-specific low-level hardware and mixer support, bypassing some generic DSP-register paths to program AKM codec, GPIO/GPO, microphone, phantom power, and stereo-board clocking.
- Important symbols:
  - HR22 register definitions on DSP port 2: `PCXHR_XLX_*`, `PCXHR_DSP_RESET`, bitfields for clock source, GPIO, mic, and phantom power.
  - `g_hr222_p_level[]`: nonlinear lookup translating logical playback volume steps to AKM codec programming values.
  - `hr222_sub_init()`, `hr222_sub_set_clock()`, `hr222_get_external_clock()`: HR22-specific init and clock handling.
  - Analog/mic helpers: `hr222_set_hw_playback_level()`, `hr222_set_hw_capture_level()`, `hr222_update_analog_audio_level()`, `hr222_micro_boost()`, `hr222_phantom_power()`.
  - IEC958 and source-selection helpers: `hr222_set_audio_source()`, `hr222_iec958_capture_byte()`, `hr222_iec958_update_byte()`.
  - ALSA mic controls: `hr222_add_mic_controls()` and related `*_info/get/put`.
- Dependencies/integration:
  - Consumed by generic driver/mixer when `mgr->is_hr_stereo` is true.
  - Shares `pcxhr_mgr` state such as `xlx_cfg`, `xlx_selmic`, `dsp_reset`, `board_has_aes1`, and `board_has_mic`.
- Risks:
  - Hardware register access is byte-oriented and stateful; `xlx_cfg`/`xlx_selmic` shadows must stay accurate.
  - Volume mapping is table-driven and intentionally approximate; any change to user-visible step definitions needs coordinated TLV/value handling.
  - `hr222_set_audio_source()` mutates capture mute state indirectly via source selection; subtle UX or routing regressions are possible.
- Study notes:
  - HR22 boards are effectively a separate hardware backend sharing only the broad ALSA/DSP scaffolding with generic PCXHR boards.
  - External clock frequency is measured from hardware ticks and then bucketed into nominal rates, unlike generic boards which read decoded status values.

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_mix22.h`
- Purpose: public declarations and HR22-specific level-range constants.
- Important symbols:
  - HR22 init/clock/GPIO/IEC958 APIs.
  - Analog level bounds: `HR222_LINE_PLAYBACK_*`, `HR222_LINE_CAPTURE_*`, `HR222_MICRO_CAPTURE_*`.
- Dependencies/integration:
  - Included by generic PCM, firmware, and mixer code to branch into HR22-specific behavior.
- Risks:
  - User-visible control ranges in mixer code rely directly on these constants matching the low-level programming tables and TLV scales.
- Study notes:
  - This header is the compact contract for “stereo card” specialization.

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_mixer.c`
- Purpose: generic ALSA mixer/control implementation for PCXHR boards, covering analog/digital volumes, playback switches, monitoring, capture source, clock mode/rates, and IEC958 status control.
- Important symbols:
  - Analog level helpers and scales: `pcxhr_update_analog_audio_level()`, `pcxhr_control_analog_level`.
  - Digital path controls: `pcxhr_update_playback_stream_level()`, `pcxhr_update_audio_pipe_level()`, `snd_pcxhr_pcm_vol`, `pcxhr_control_pcm_switch`.
  - Monitoring controls: `pcxhr_control_monitor_vol`, `pcxhr_control_monitor_sw`.
  - Source/clock controls: `pcxhr_set_audio_source()`, `pcxhr_control_audio_src`, `pcxhr_control_clock_type`, `pcxhr_control_clock_rate`.
  - IEC958 helpers: `pcxhr_iec958_*` variants for playback/capture mask/data.
  - `pcxhr_create_mixer()`, `pcxhr_init_audio_levels()`.
- Dependencies/integration:
  - Uses generic DSP messaging from `pcxhr_core`.
  - Branches to `hr222_*` helpers for stereo-board hardware differences.
  - Consumes board capability flags from `pcxhr_mgr` to shape enum item counts and routing behavior.
- Risks:
  - Many controls update hardware immediately under `mixer_mutex`; failures mostly return changed state without rollback of cached software values.
  - Capture-source enum size depends on `board_has_aes1` and `board_has_mic`; mismatches in capability detection would expose invalid userspace choices.
  - IEC958 write path updates bits incrementally per changed bit, which is correct but potentially slow and harder to debug.
- Study notes:
  - The mixer is heavily state-cached in `struct snd_pcxhr`; hardware is programmed from cached values, not read back.
  - Monitoring and digital playback use distinct DSP commands: stream-level adjust for playback substreams, audio-level adjust for per-pipe monitoring/capture.
  - The first card owns shared board-wide controls such as clock mode/rates.

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_mixer.h`
- Purpose: single-function header exposing mixer creation.
- Important symbols:
  - `pcxhr_create_mixer(struct pcxhr_mgr *mgr)`
- Dependencies/integration:
  - Called from firmware bring-up once DSP/pipe configuration has completed.
- Risks:
  - Minimal by itself; its importance is that mixer creation is deferred until after firmware/DSP init rather than done at probe allocation time.
- Study notes:
  - This split reinforces the driver’s two-phase initialization model: PCI/card objects first, usable audio controls later.

## `sources/bpf-next/sound/pci/riptide/Makefile`
- Purpose: Kbuild stub for the Riptide ALSA PCI driver.
- Important symbols/configuration:
  - `snd-riptide-y := riptide.o`
  - `obj-$(CONFIG_SND_RIPTIDE) += snd-riptide.o`
- Dependencies/integration:
  - Builds a single-object module gated by `CONFIG_SND_RIPTIDE`.
- Risks:
  - None visible here beyond the usual single-translation-unit coupling.
- Study notes:
  - Contrasts with `pcxhr`’s multi-file split; useful as a baseline for subsystem complexity in this repository subset.
