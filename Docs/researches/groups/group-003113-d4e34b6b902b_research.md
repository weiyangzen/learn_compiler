## `sources/bpf-next/drivers/ps3/ps3av.c`
Purpose: core PS3 AV backend driver that probes the PS3 AV settings vuart device, tracks hardware ports/modes, and exports higher-level video/audio mode APIs used by other PS3 code.

Important symbols/configuration: global `ps3av` singleton holds device state, `video_mode_table[]` maps logical mode IDs to wire format/aspect/resolution, `cmd_table[]` whitelists supported CIDs, `timeout` module param controls vuart polling, `safe_mode` forces conservative HDMI auto-mode selection.

Dependencies: relies on `asm/ps3av.h` packet/layout constants, low-level vuart helpers from `vuart.h`, and command helpers implemented in `ps3av_cmd.c`; uses workqueues/completions/mutexes for serialized command I/O and deferred video-mode switching.

Integration role: owns the command transport (`ps3av_do_pkt()`), startup/shutdown registration (`ps3_vuart_port_driver`), monitor probing, region-based fallback mode selection, and exported symbols like `ps3av_set_video_mode()`, `ps3av_set_audio_mode()`, and mute helpers.

Risks: singleton/global state prevents multi-device support; many paths collapse errors to `-1`, losing diagnostics; mode changes depend on sleeps/workqueue timing; `ps3av_set_audio_mode()` iterates `num_of_audio` but indexes `ps3av->av_port[i]`, which mixes AV/SPDIF accounting and is worth checking against port-array sizing/intent.

Study notes: read `ps3av_do_pkt()` and `ps3av_auto_videomode()` first; they explain transport and policy. The monitor quirk table and `ps3av_resbit2id()` encode practical compatibility behavior.

## `sources/bpf-next/drivers/ps3/ps3av_cmd.c`
Purpose: packet-construction and command wrapper layer for PS3 AV operations, translating generic mode/audio settings into firmware packet formats sent through `ps3av_do_pkt()`.

Important symbols/configuration: conversion tables `ps3av_video_fmt_table[]`, `ps3av_cs_video2av_table[]`, and `ps3av_vid_video2av_table[]`; command entry points like `ps3av_cmd_init()`, `ps3av_cmd_avb_param()`, `ps3av_cmd_audio_mode()`; helpers that fill packet blobs for batch AVB sends.

Dependencies: depends on `ps3av.c` exports (`ps3av_do_pkt()`, `ps3av_set_hdr()`, `ps3av_video_mode2res()`), PS3 AV packet/status definitions from `asm/ps3av.h`, and `ps3_gpu_mutex` from `asm/ps3gpu.h` to serialize AVB programming with GPU-related operations.

Integration role: bridges policy from `ps3av.c` to firmware ABI; batch packet builders are consumed during video/audio mode programming, while simple wrappers expose one-command transactions for init, mute, monitor info, HDMI mode, and hardware config.

Risks: `ps3av_cnv_ns()` appears to index `ps3av_ns_table` with `PS3AV_CMD_AUDIO_FS_44K - BASE` instead of `fs - BASE`, which would always select the first row and looks like a real bug in N/CTS calculation; several helpers silently fall back to defaults after logging, which can mask invalid caller values.

Study notes: distinguish packet builders returning byte lengths (`ps3av_cmd_set_*`) from command senders returning status. `ps3av_cmd_set_audio_mode()` is the main place where channel layout, source, and IEC channel-status bits are derived.

## `sources/bpf-next/drivers/ps3/ps3stor_lib.c`
Purpose: shared PS3 storage-bus setup/teardown and I/O helper library for storage drivers.

Important symbols/configuration: `ps3_flash_workaround` delays disk close while flash is open; `ps3stor_setup()` allocates IRQ/event/DMA plumbing and probes accessible regions; `ps3stor_read_write_sectors()` and `ps3stor_send_command()` wrap LV1 async operations with completion waiting.

Dependencies: uses hypervisor calls from `asm/lv1call.h`, PS3 storage structs/API from `asm/ps3stor.h`, DMA mapping, IRQ registration, and system-bus event ports.

Integration role: lower-level PS3 storage drivers are expected to provide a prepared `struct ps3_storage_device` with bounce buffer/region metadata, then call setup/teardown and the exported I/O helpers.

Risks: accessible-region probing issues real reads against every region; first accessible region wins even if multiple exist; `ps3stor_close_hv_device()` workaround intentionally defers resource release and could surprise teardown ordering; I/O helpers return `-1` for submission failure but LV1 status codes otherwise, so callers must distinguish conventions.

Study notes: the file is mostly lifecycle glue. The most PS3-specific logic is the flash/disk close workaround and region accessibility probe.

## `sources/bpf-next/drivers/ps3/sys-manager-core.c`
Purpose: tiny late-binding core for PS3 system-manager power control.

Important symbols/configuration: static `ps3_sys_manager_ops` stores callbacks; `ps3_sys_manager_register_ops()` copies the provider’s ops; `ps3_sys_manager_power_off()`, `restart()`, and `halt()` are exported control entry points.

Dependencies: depends on `struct ps3_sys_manager_ops` and PS3 LV1 pause support from `asm/lv1call.h`/`asm/ps3.h`.

Integration role: lets a loadable sys-manager implementation register platform-specific restart/poweroff hooks while generic callers use stable exported functions.

Risks: no unregister/reset path; callbacks are copied wholesale and assumed valid after registration; halt is an infinite loop after disabling IRQs, so any failed power-off/restart callback becomes terminal.

Study notes: this is an indirection shim, not a full driver. The key design point is static late binding via exported ops.

## `sources/bpf-next/drivers/ps3/vuart.h`
Purpose: shared interface for PS3 virtual UART ports and drivers.

Important symbols/configuration: `struct ps3_vuart_port_driver` extends `ps3_system_bus_driver` with `probe/remove/shutdown/work`; `struct ps3_vuart_stats`, `struct ps3_vuart_work`, and trigger/interrupt APIs describe runtime support.

Dependencies: rooted in `asm/ps3.h` system-bus types and workqueue infrastructure.

Integration role: consumers like `ps3av.c` register a vuart-port driver and use the read/write/interrupt helpers declared here to exchange firmware packets.

Risks: header exposes low-level async RX/TX controls without documenting ordering/lifetime rules; callers must understand system-bus ownership and work conversion helpers themselves.

Study notes: useful as the transport contract for all `drivers/ps3` vuart-based code. `ps3_system_bus_dev_to_vuart_drv()` and `ps3_vuart_work_to_system_bus_dev()` are the main type adapters.

## `sources/bpf-next/drivers/ptp/Kconfig`
Purpose: Kconfig menu for the PTP clock subsystem and specific PHC drivers.

Important symbols/configuration: `PTP_1588_CLOCK` is the core subsystem toggle; `PTP_1588_CLOCK_OPTIONAL` is a dependency shim for drivers that can build against dummy helpers when core PTP is off; per-driver symbols gate hardware support like `PTP_1588_CLOCK_IDTCM`, `PTP_DFL_TOD`, `PTP_1588_CLOCK_KVM`, etc.

Dependencies: ties PTP core to `NET`, `POSIX_TIMERS`, `PPS`, `NET_PTP_CLASSIFY`, and per-platform requirements like `PCI`, `I2C`, `PHYLIB`, `ARCH_SUPPORTS_INT128`.

Integration role: build-time switchboard for the files under `drivers/ptp`, controlling whether drivers become built-ins/modules and enforcing architecture/subsystem constraints.

Risks: `PTP_1588_CLOCK_OPTIONAL` exists specifically to avoid core-vs-driver link mode mismatches; drivers that ignore it can create invalid built-in/module combinations.

Study notes: this file shows the supported PTP hardware scope and the intended dependency model more clearly than the C files.

## `sources/bpf-next/drivers/ptp/Makefile`
Purpose: object composition and per-config build mapping for the PTP subsystem.

Important symbols/configuration: `ptp-y` defines the core module composition; `ptp_kvm-*` selects arch-specific KVM sources; `obj-$(CONFIG_...)` lines map Kconfig symbols to driver objects.

Dependencies: directly coupled to `drivers/ptp/Kconfig`; assumes the core module aggregates `ptp_clock.o`, `ptp_chardev.o`, `ptp_sysfs.o`, and `ptp_vclock.o`.

Integration role: this is the mechanical link between configuration and final kernel objects/modules.

Risks: missing object additions here silently orphan source files from the build; `ptp_kvm` composition depends on architecture config and can change linked objects without a distinct top-level source.

Study notes: use this to confirm whether a source file is standalone, built into `ptp.o`, or conditionally aggregated.

## `sources/bpf-next/drivers/ptp/ptp_chardev.c`
Purpose: character-device / posix-clock user API implementation for PTP clocks, covering ioctls, event queues, poll/read semantics, and pin/event configuration mediation.

Important symbols/configuration: `ptp_open()` allocates a per-fd `timestamp_event_queue`; `ptp_ioctl()` dispatches all userspace commands; helpers validate/extinguish pin functions, EXTS/PerOut/PPS requests, and system-offset sampling APIs.

Dependencies: depends on `ptp_private.h` internal types, `struct ptp_clock_info` driver callbacks, posix clock infrastructure, debugfs, and capability checks.

Integration role: common front end shared by all PTP drivers registered through `ptp_clock_register()`. Driver-specific behavior comes through `info->enable`, `gettime/gettimex/getcrosststamp`, `verify`, and pin config arrays.

Risks: ioctl behavior is heavily capability/flag dependent, so driver `supported_*_flags` correctness matters; queue masking is per-open-file and easy to miss when debugging “missing” events; many paths rely on modern scoped guard helpers, so lock behavior is concise but easy to skim past.

Study notes: read `ptp_ioctl()` as the API map, then `ptp_open()/ptp_read()` for event delivery semantics. This file is where ABI validation lives.

## `sources/bpf-next/drivers/ptp/ptp_clock.c`
Purpose: core PTP clock class/registration layer, shared event fanout, POSIX clock operations, PPS integration, and module init/exit.

Important symbols/configuration: `ptp_class`, `ptp_clocks_map`, `ptp_clock_register()/unregister()`, `ptp_clock_event()`, and `ptp_clock_ops`; queue helpers manage timestamp ring buffers; worker support is built around `do_aux_work`.

Dependencies: depends on `ptp_private.h`, debugfs, xarray, posix clocks, PPS, and generic device/class infrastructure.

Integration role: all PHC drivers plug in here by providing `struct ptp_clock_info`; this file creates the device node/class instance, default queue, optional auxiliary kworker, debugfs hooks, and event distribution to per-open queues.

Risks: registration has a long unwind path; errors in driver callbacks can leak complexity into userspace behavior; `ptp_clock_release()` assumes an initial queue exists and removes the first list entry unconditionally; free-running clock rejection in `adjtime/settime` depends on `ptp_clock_freerun()` state external to this file.

Study notes: `ptp_clock_register()` is the main lifecycle function. `ptp_clock_event()` plus `ptp_chardev.c` explains how hardware interrupts become readable extts/PPS events.

## `sources/bpf-next/drivers/ptp/ptp_clockmatrix.c`
Purpose: full PHC driver for Renesas/IDT ClockMatrix timing devices, including firmware loading, multi-ToD/multi-PLL channel bring-up, time/frequency/phase adjustment, per-output sync, and EXTS polling.

Important symbols/configuration: module param `firmware`; per-channel `struct idtcm_channel`; firmware-version abstraction via `IDTCM_FW_REG()`/`fw_ver`; two capability tables (`idtcm_caps` and `_deprecated`) select newer vs older settime/adjtime semantics; `tod_mask`, per-channel `pll`, and `output_mask` are firmware-driven configuration knobs.

Dependencies: depends on MFD `rsmu` regmap/lock, register definitions from `idt8a340_reg.h`, PTP core, firmware loader, delayed work, and `ptp_private.h` helpers like `ptp_find_pin()`.

Integration role: registers up to `MAX_TOD` independent PHCs, with non-PHC ToD channels still used for EXTS capture. It sits atop the common PTP core and exposes hardware-specific `adjfine/adjtime/adjphase/enable/do_aux_work`.

Risks: very stateful driver with firmware-version branches, delayed EXTS polling, and multiple hardware programming modes; firmware contents can override masks and PLL routing; `idtcm_load_firmware()` treats some parsed addresses as driver-side metadata and writes others directly, so malformed firmware is a significant trust boundary.

Study notes: start with `idtcm_probe()`, `set_default_masks()`, and `idtcm_enable_channel()`. Then study one time path (`idtcm_gettime`/`settime`/`adjtime`) and one event path (`idtcm_extts_enable` -> `idtcm_extts_check`).

## `sources/bpf-next/drivers/ptp/ptp_clockmatrix.h`
Purpose: shared constants and state structures for the ClockMatrix driver.

Important symbols/configuration: firmware filename and limits (`MAX_TOD`, `MAX_PLL`, `MAX_REF_CLK`), default ToD/PLL/output-mask addresses, phase-pull-in thresholds, `enum fw_version`, `enum ptp_pll_mode`, and the layouts of `struct idtcm_channel`, `struct idtcm`, and firmware record `struct idtcm_fwrc`.

Dependencies: includes PTP, regmap, ktime, and hardware register headers.

Integration role: defines the persistent driver model used by `ptp_clockmatrix.c`, especially per-channel register block addresses, operating mode callbacks, EXTS bookkeeping, and firmware metadata.

Risks: many magic defaults live here, so misreading these macros can mislead debugging; `struct idtcm_channel` mixes public PTP callbacks with private hardware register offsets and mode callbacks, making it the central mutable state object.

Study notes: read this header before the C file to decode channel fields like `tod_read_primary`, `hw_dpll_n`, `sync_src`, and `output_mask`.

## `sources/bpf-next/drivers/ptp/ptp_dfl_tod.c`
Purpose: PHC driver for Intel FPGA DFL ToD hardware feature.

Important symbols/configuration: register map macros for time, period, fine/coarse adjustment, and drift adjustment; `struct dfl_tod` holds MMIO base, spinlock, and PTP registration; `dfl_tod_clock_ops` exposes `adjfine`, `adjtime`, `gettimex64`, and `settime64`.

Dependencies: depends on DFL bus APIs, MMIO polling helpers, PTP kernel API, and bitfield helpers.

Integration role: registers one PTP clock per discovered DFL ToD feature and translates generic PTP operations into MMIO register programming under `tod_lock`.

Risks: fine adjustment math derives rate/period from hardware frequency and reduces numerator/denominator until register widths fit; coarse adjustment reads current time and rewrites absolute time, so caller-visible atomicity depends on the register snapshot semantics described in comments.

Study notes: the two adjustment strategies are the key: `dfl_tod_adjust_fine()` programs drift, while `dfl_tod_adjust_time()` chooses between bounded in-hardware period perturbation and coarse rewrite.

## `sources/bpf-next/drivers/ptp/ptp_dte.c`
Purpose: Broadcom DTE PTP timer driver for a simple NCO-backed PHC.

Important symbols/configuration: raw NCO register macros, wrap/overflow constants, `struct ptp_dte` state with software wrap tracking, and `ptp_dte_caps`.

Dependencies: platform device/MMIO APIs plus the common PTP clock core.

Integration role: maps PTP time/frequency adjustments onto a hardware NCO register set and registers a single PHC instance.

Risks: time representation is split across truncated register fields with software compensation for ignored low bits and multi-wrap tracking; suspend/resume manually saves/restores registers and special-cases `DTE_NCO_OVERFLOW_REG` formatting, so power-management bugs would directly corrupt time continuity.

Study notes: `dte_read_nco_with_ovf()` and `dte_write_nco_delta()` are the interesting logic; the rest is straightforward PTP wrapper code.

## `sources/bpf-next/drivers/ptp/ptp_fc3.c`
Purpose: PHC driver for Renesas/IDT FemtoClock3 devices, combining a software timecounter with TDC-based external phase measurement and LPF-based phase/frequency control.

Important symbols/configuration: module param `firmware`; `struct idtfc3` holds regmap, hardware-derived timing parameters, and software timecounter state; `idtfc3_caps` advertises one perout and one EXTS channel with `PTP_EXT_OFFSET` support.

Dependencies: depends on `rsmu` MFD/regmap, `idtRC38xxx_reg.h`, firmware loading, `ptp_private.h`, and PTP core worker/event support.

Integration role: firmware initializes hardware, then the driver calibrates/configures TDC/LPF, registers one PHC, periodically advances its software timecounter via `do_aux_work`, and emits `PTP_CLOCK_EXTOFF` events from continuous TDC measurements.

Risks: the authoritative time is partly software-maintained (`ns`, `last_counter`) rather than purely read from hardware; correctness depends on periodic worker execution and counter-wrap math. Firmware parse/write is again a strong trust boundary.

Study notes: understand the three subsystems separately: timecounter (`idtfc3_timecounter_*`), control words (`_adjphase/_adjfine`), and TDC event path (`get_tdc_meas_continuous()`).

## `sources/bpf-next/drivers/ptp/ptp_fc3.h`
Purpose: state definitions for the FemtoClock3 driver.

Important symbols/configuration: `FW_FILENAME`, `MAX_FFO_PPB`, `TDC_GET_PERIOD`, and `struct idtfc3` fields for regmap access, hardware parameters, TDC polarity/frequencies, software timecounter, and write-overhead accounting.

Dependencies: includes PTP and regmap types; depends on an `idtfc3_hw_param` type defined elsewhere.

Integration role: captures all long-lived state consumed by `ptp_fc3.c`, especially the derived frequencies/counts used for conversions and worker scheduling.

Risks: many fields are derived at runtime from firmware/hardware and must stay internally consistent; bugs here manifest as silent time drift rather than obvious faults.

Study notes: `sub_sync_count`, `ns_per_sync`, `ns_per_counter`, and `tdc_offset_sign` are the key derived quantities to track through the C file.

## `sources/bpf-next/drivers/ptp/ptp_idt82p33.c`
Purpose: PHC driver for IDT/Renesas 82P33xxx clock devices with firmware loading, per-PLL PHC registration, EXTS polling, per-output control, DCO/DDCO adjustment, and triggered ToD reads/writes.

Important symbols/configuration: module params `phase_snap_threshold` and `firmware`; two-channel `pin_config`; per-channel state in `struct idt82p33_channel`; driver-level masks `pll_mask`, `output_mask`, and `extts_mask` can be overridden by firmware metadata records.

Dependencies: depends on `rsmu` regmap/lock, `idt82p33_reg.h`, delayed work, PTP core, and `ptp_private.h` pin/event helpers.

Integration role: can register up to two PHCs, one per enabled PLL, while disabled PLL channels may still serve EXTS infrastructure. Exposes write-phase, fine frequency, adjtime, perout, and EXTS through standard `ptp_clock_info`.

Risks: adjtime path has several modes and workarounds (`ddco`, immediate snap, internal-triggered write, delayed workaround) that are timing sensitive; firmware parsing both updates device registers and alters driver masks, so bad firmware can change topology and runtime behavior.

Study notes: begin with `idt82p33_probe()` and `idt82p33_enable_channel()`. For runtime behavior, `idt82p33_adjtime()` and `idt82p33_extts_enable()/extts_check()` are the highest-signal paths.

## `sources/bpf-next/drivers/ptp/ptp_idt82p33.h`
Purpose: constants and state layout for the 82P33xxx PTP driver.

Important symbols/configuration: firmware filename, channel/output limits, adjustment thresholds, phase resolution constants, default PLL/output masks, and structs `idt82p33_channel`, `idt82p33`, and `idt82p33_fwrc`.

Dependencies: includes PTP-related types, regmap, and hardware register definitions.

Integration role: supplies the driver’s private ABI: per-channel register addresses, EXTS bookkeeping, DDCO state, delayed work, and shared device-level masks/overhead data.

Risks: threshold and default-mask macros directly affect runtime adjustment strategy and channel exposure; `WRITE_PHASE_OFFSET_LIMIT` and `IDT_T0DPLL_PHASE_RESOL` encode hardware bounds that user-visible phase adjustment must respect.

Study notes: this header is the quickest way to decode channel fields like `dpll_tod_trigger`, `dpll_freq_cnfg`, and `discard_next_extts` when reading the implementation.
