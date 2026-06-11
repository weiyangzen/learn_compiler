## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gk110.c`
- Purpose: GK110 PMU backend wiring plus `gk110_pmu_pgob()`, a register-script routine for PMU power-gating/bring-up style sequencing.
- Important symbols/deps: aliases `gf119_pmu_code/data` to GK110 firmware blobs from `fuc/gf119.fuc4.h`; `gk110_pmu` reuses `gt215_pmu_*` messaging/init, `gf100_pmu_*` enable/reset, and exposes `.pgob = gk110_pmu_pgob`.
- Integration/risk/study notes: `gk110_pmu_new()` selects a no-firmware path via `nvkm_pmu_new_()`. `gk110_pmu_pgob()` hard-codes many magic MMIO writes and polls, ignores its `enable` argument entirely, and is fragile to undocumented register semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gk208.c`
- Purpose: GK208 PMU variant table; mostly a firmware/code-data binding layer.
- Important symbols/deps: loads `gk208_pmu_code/data` from `fuc/gk208.fuc5.h`; reuses GT215/GF100 PMU ops and GK110’s `gk110_pmu_pgob`.
- Integration/risk/study notes: constructor is a thin `nvkm_pmu_new_()` wrapper. Behavior depends almost entirely on shared helpers and embedded firmware image, so regressions are likely to come from shared code or firmware mismatch rather than this file.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gk20a.c`
- Purpose: Tegra GK20A PMU implementation focused on software DVFS rather than uploaded PMU firmware.
- Important symbols/deps: `struct gk20a_pmu`, `gk20a_pmu_dvfs_*` helpers, `nvkm_alarm`; depends on `clk`, `volt`, `timer`, and falcon perf counters at slots `BUSY_SLOT`/`CLK_SLOT`.
- Integration/risk/study notes: periodic `gk20a_pmu_dvfs_work()` samples utilization, smooths load, and asks clock code to change `pstate`. Global static `gk20a_dvfs_data` is shared, `gk20a_pmu_new()` leaks allocated memory on `nvkm_pmu_ctor()` failure, and DVFS correctness depends on CLK/VOLT becoming ready after PMU init.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gm107.c`
- Purpose: GM107 PMU variant descriptor.
- Important symbols/deps: remaps `gk208.fuc5.h` symbol names to `gm107_pmu_code/data`; uses GT215 messaging/init path and GF100 enable/reset path.
- Integration/risk/study notes: no custom init/intr/send logic beyond the function table. Study this as a “firmware payload swap” pattern used by later PMU generations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gm200.c`
- Purpose: GM200 PMU falcon backend with explicit falcon bind operations and a no-firmware fallback.
- Important symbols/deps: `gm200_pmu_flcn_bind_stat()`, `gm200_pmu_flcn_bind_inst()`, exported `gm200_pmu_flcn`; depends on generic GM200 falcon helpers declared elsewhere.
- Integration/risk/study notes: `gm200_pmu` only provides `.flcn` and `.reset`; firmware loading is intentionally absent and `gm200_pmu_nofw()` just warns. Binding code programs DMA indices and physical targets directly, so ABI mistakes here break PMU microcode addressing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gm20b.c`
- Purpose: Secure-firmware PMU path for Tegra GM20B, including ACR bootstrapping, WPR init, init-message parsing, and queue setup.
- Important symbols/deps: `gm20b_pmu_acr_*`, `gm20b_pmu_initmsg()`, `gm20b_pmu_recv()`, `gm20b_pmu_load()`; depends on `subdev/acr.h`, `nvfw/flcn.h`, `nvfw/pmu.h`, falcon cmdq/msgq helpers, and firmware blobs declared with `MODULE_FIRMWARE`.
- Integration/risk/study notes: flow is `load sig/image/desc` -> `falcon_start` with secure args -> parse init message -> initialize queues -> init WPR. Risks include strict message format assumptions, timeout-sensitive bootstrap, and TODO shutdown handling in `gm20b_pmu_fini()`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gp102.c`
- Purpose: GP102 PMU falcon description with newer engine reset semantics.
- Important symbols/deps: `gp102_pmu_flcn` swaps in `gp102_flcn_reset_eng` and `gm200_flcn_bind_stat`; `gp102_pmu_new()` rejects creation when GSP RM is active.
- Integration/risk/study notes: firmware support remains “no fw” via `gm200_pmu_nofw`. The GSP gate is important: PMU ownership is delegated away in GSP-managed systems.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gp10b.c`
- Purpose: GP10B extends the GM20B secure PMU path with multi-falcon bootstrap support.
- Important symbols/deps: `gp10b_pmu_acr_bootstrap_multiple_falcons()`, `gp10b_pmu_acr`; reuses `gm20b_pmu`, `gm20b_pmu_load()`, and ACR build helpers from GM20B.
- Integration/risk/study notes: firmware flow is still GM20B-style, but ACR can now bootstrap FECS/GPCCS together. `wpr_lo/hi` are hard-coded `0 /*XXX*/`, signalling incomplete or externally-fixed WPR addressing assumptions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gt215.c`
- Purpose: Legacy PMU implementation with explicit host<->PMU ringbuffer protocol, interrupt handling, firmware upload, and synchronous reply waiting.
- Important symbols/deps: `gt215_pmu_send/recv/intr/init/fini`, `gt215_pmu_flcn`, `gt215_pmu`; depends on raw MMIO registers under `0x10a*`, `wait_event`, `schedule_work`, and firmware arrays from `fuc/gt215.fuc3.h`.
- Integration/risk/study notes: this is the base transport reused by many later PMU variants. Risks include single outstanding synchronous reply tracking, busy-wait MMIO locking on `0x10a580`, and lots of magic register programming during boot.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/memx.c`
- Purpose: header-style implementation of PMU MEMX scripting support, batching register operations into PMU-executed scripts.
- Important symbols/deps: `struct nvkm_memx`, `nvkm_memx_init/fini`, `nvkm_memx_wr32/wait/nsec/train/...`; depends on PMU messaging constants like `PROC_MEMX` and shared PMU data-segment access registers.
- Integration/risk/study notes: commands are cached in `c.data[64]` and flushed by `memx_out()`. File is unusual because it is a `.c` guarded like a header; sequencing is fragile, some commands force immediate flush because “fuc can't handle multiple,” and `nvkm_memx_fini()` ignores send errors when `exec` is true.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/priv.h`
- Purpose: private PMU interface contract for this subdirectory.
- Important symbols/deps: `struct nvkm_pmu_func`, `struct nvkm_pmu_fwif`, exported helpers for GT215/GF100/GM200/GM20B paths, and PMU constructor declarations.
- Integration/risk/study notes: this is the key table-driven abstraction layer; per-chip files mostly fill `nvkm_pmu_func` and `nvkm_pmu_fwif`. Study it first to understand which hooks are optional and where firmware loading plugs in.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/privring/Kbuild`
- Purpose: build manifest for `privring` subdevice implementations.
- Important symbols/deps: adds GF100/GF117/GK104/GK20A/GM200/GP10B object files to `nvkm-y`.
- Integration/risk/study notes: confirms architecture coverage and that privring is built into `nvkm` unconditionally when this directory is enabled.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/privring/gf100.c`
- Purpose: GF100 privring interrupt decode and initialization.
- Important symbols/deps: `gf100_privring_intr_*()` decoders for HUB/ROP/GPC, `gf100_privring_intr()`, `gf100_privring_init()`.
- Integration/risk/study notes: interrupt handler enumerates fault sources based on count registers, logs details, then kicks a reset/ack sequence via `0x121c4c`. Heavy register hard-coding and post-fault recovery polling make this sensitive to hardware layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/privring/gf117.c`
- Purpose: GF117-specific privring init variant reusing GF100 interrupt logic.
- Important symbols/deps: only `gf117_privring_init()` differs, enabling an extra register block `0x1223b0`.
- Integration/risk/study notes: small delta file showing that many generational changes are init-register tweaks rather than new control flow.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/privring/gk104.c`
- Purpose: GK104 privring interrupt decode/init for changed MMIO layout and wider block spacing.
- Important symbols/deps: `gk104_privring_intr_*()`, `gk104_privring_intr()`, `gk104_privring_init()`; uses `0x1200xx` top-level registers and `0x0800` block strides.
- Integration/risk/study notes: `preinit` and `init` both point to the same function, suggesting early setup matters. Compared with GF100, address map and init magic changed substantially.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/privring/gk20a.c`
- Purpose: GK20A privring handling focused on ring reset/init rather than detailed per-engine decode.
- Important symbols/deps: `gk20a_privring_init_privring_ring()`, `gk20a_privring_intr()`, `gk20a_privring_init()`.
- Integration/risk/study notes: interrupt path simply detects reset-worthy status bits, reinitializes the ring, and acknowledges. Comments note a clock-timeout workaround, so reliability is hardware-timing-sensitive.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/privring/gm200.c`
- Purpose: GM200 privring front-end with GSP ownership gating.
- Important symbols/deps: function table only exposes `.intr = gk104_privring_intr`; `gm200_privring_new()` returns `-ENODEV` when GSP RM is active.
- Integration/risk/study notes: no chip-specific init here; likely either unnecessary or handled elsewhere. Study alongside GP102/GP100-era GSP exclusions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/privring/gp10b.c`
- Purpose: GP10B privring init variant with GK104-style interrupt handler.
- Important symbols/deps: `gp10b_privring_init()` clears `0x1200a8`, initializes the ring, and sets timeout config at `0x009080`.
- Integration/risk/study notes: similar minimal-delta pattern as GF117. Hardware behavior appears mostly inherited from GK104, with only reset/init register differences.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/privring/priv.h`
- Purpose: private header for privring implementations.
- Important symbols/deps: only declares shared interrupt helpers `gf100_privring_intr()` and `gk104_privring_intr()`.
- Integration/risk/study notes: the interface surface is intentionally tiny; most privring variants are thin wrappers over these shared handlers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/Kbuild`
- Purpose: build manifest for thermal/fan/clockgating support.
- Important symbols/deps: includes common core files plus chipset-specific therm implementations from NV40 through GP100.
- Integration/risk/study notes: useful map of feature layering: `base/fan/temp/ic` are generic, per-chip files mainly bind sensor/PWM/clkgate behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/base.c`
- Purpose: generic thermal control core covering temperature queries, automatic fan policy, clockgating lifecycle, suspend/resume, and subdev plumbing.
- Important symbols/deps: `nvkm_therm_update()`, `nvkm_therm_fan_mode()`, `nvkm_therm_attr_get/set()`, `nvkm_therm_ctor/new_()`; depends on `timer`, `pmu`, and function hooks in `struct nvkm_therm_func`.
- Integration/risk/study notes: this is the central policy engine; chip files mostly supply sensor/PWM/alarm implementations. Locking spans spinlocks plus timer alarms, and auto fan mode is blocked when PMU firmware controls fans on Fermi.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fan.c`
- Purpose: generic fan speed smoothing, tachometer fallback sensing, BIOS policy parsing, and fan backend selection.
- Important symbols/deps: `nvkm_fan_update()`, `nvkm_therm_fan_*`, `nvkm_therm_fan_ctor()`; depends on BIOS fan tables, GPIO, timer alarms, and backend creators `fanpwm/fantog/fannil`.
- Integration/risk/study notes: fan updates are intentionally gradual unless immediate; this drives user-visible acoustics. Tach fallback busy-waits GPIO transitions and may be imprecise at edge RPM ranges.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fannil.c`
- Purpose: dummy fan backend for boards without controllable fan hardware.
- Important symbols/deps: `nvkm_fannil_create()`, `nvkm_fannil_get/set()`.
- Integration/risk/study notes: both operations return `-ENODEV`, allowing higher layers to degrade gracefully while still instantiating a `fan` object.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fanpwm.c`
- Purpose: PWM-based fan backend using therm PWM hooks and BIOS PWM metadata.
- Important symbols/deps: `struct nvkm_fanpwm`, `nvkm_fanpwm_get/set/create()`; depends on therm `pwm_get/pwm_set/pwm_ctrl/pwm_clock`, GPIO polarity, BIOS fan type.
- Integration/risk/study notes: polarity inversion differs by card generation and GPIO flags. Creation intentionally refuses unsupported hardware or toggle-only BIOS descriptions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fantog.c`
- Purpose: GPIO toggle-based fan backend for hardware lacking native PWM.
- Important symbols/deps: `struct nvkm_fantog`, `nvkm_fantog_update()`, alarm-driven duty emulation, optional disabling of hardware PWM first.
- Integration/risk/study notes: emulates PWM in software at a fixed 10 Hz period, so timing jitter or delayed alarms directly affect effective duty cycle and acoustic behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/g84.c`
- Purpose: G84 thermal sensor/alarm implementation with hardware threshold IRQ handling and hysteresis emulation.
- Important symbols/deps: `g84_temp_get()`, `g84_sensor_setup()`, `g84_therm_program_alarms()`, `g84_therm_intr()`, `g84_therm_threshold_hyst_emulation()`.
- Integration/risk/study notes: this is the richest hardware-threshold path in the set; newer chips often fall back to polling instead. Threshold state tracking must stay synchronized with reprogrammed MMIO thresholds to avoid duplicate/missed events.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/gf100.c`
- Purpose: helper for Fermi clockgating register pack initialization.
- Important symbols/deps: `gf100_clkgate_init()` iterates `nvkm_therm_clkgate_pack`/`init` arrays and writes repeated values.
- Integration/risk/study notes: file intentionally omits full Fermi clockgating enable/fini policy, with a comment saying support is not fully understood.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/gf100.h`
- Purpose: small header for shared Fermi-family clockgating data types.
- Important symbols/deps: `struct gf100_idle_filter { fecs, hubmmu; }`.
- Integration/risk/study notes: consumed by GK104 thermal clockgating code to program idle filter “magic” registers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/gf119.c`
- Purpose: GF119 thermal implementation with PWM source decoding and tach setup.
- Important symbols/deps: `pwm_info()`, `gf119_fan_pwm_ctrl/get/set/clock()`, `gf119_therm_init()`, `gf119_therm` function table.
- Integration/risk/study notes: PWM routing is inferred from GPIO register contents, and unknown encodings log errors. Alarm handling falls back to polling rather than G84-style hardware threshold IRQs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/gk104.c`
- Purpose: GK104 thermal implementation plus explicit engine clockgating sequencing.
- Important symbols/deps: `gk104_clkgate_enable/fini()`, `gk104_clkgate_engine_info[]`, `gk104_idle_filter`, `gk104_therm_new_()`.
- Integration/risk/study notes: clockgating iterates a per-engine order table and skips absent engines using `nvkm_device_subdev()`. This file shows how generic therm core and GF100 pack init are composed into a per-generation power policy.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/gk104.h`
- Purpose: private GK104 thermal/clkgate declarations.
- Important symbols/deps: `gk104_therm()` cast helper, `struct gk104_clkgate_engine_info`, `struct gk104_therm`, exported engine-order and idle-filter tables.
- Integration/risk/study notes: the derived `gk104_therm` object extends base therm only with clockgating metadata.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/gm107.c`
- Purpose: GM107 thermal variant with hardwired PWM registers.
- Important symbols/deps: `gm107_fan_pwm_ctrl/get/set/clock()` and `gm107_therm` function table; reuses common temp and tach helpers.
- Integration/risk/study notes: PWM control is “nothing to do, hardwired”, so only raw divisor/duty reads/writes matter. This is a simpler Maxwell fan backend than GF119’s GPIO/PWM mux logic.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/gm200.c`
- Purpose: minimal GM200 thermal support.
- Important symbols/deps: `gm200_therm` only supplies `init`, `fini`, `temp_get`, and polling alarms.
- Integration/risk/study notes: no PWM or tach hooks are provided, so fan functionality depends on generic detection finding something usable elsewhere or not being supported.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/gp100.c`
- Purpose: GP100 temperature sensor reader for GSP-era hardware.
- Important symbols/deps: `gp100_temp_get()` reads `0x020460`, checks “SHADOWed” and valid bits, and returns the integer temperature field.
- Integration/risk/study notes: constructor refuses setup when GSP RM owns the device. Alarms are polling-only, and no fan/PWM controls are defined here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/gt215.c`
- Purpose: GT215 thermal implementation with fan tach setup/readback.
- Important symbols/deps: `gt215_therm_fan_sense()`, `gt215_therm_init()`, `gt215_therm` function table; reuses NV50 PWM ops and G84 sensor support.
- Integration/risk/study notes: tachometer path converts revolutions-per-second counter to RPM using a fixed `*60/2` scale, so correctness depends on hardware pulse semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/ic.c`
- Purpose: probes external I2C monitoring chips and attaches one to the thermal subsystem.
- Important symbols/deps: `probe_monitoring_device()`, static `nv_board_infos[]`, `nvkm_therm_ic_ctor()`; depends on BIOS extdev tables, I2C bus probing, and Linux hwmon client detection.
- Integration/risk/study notes: tries BIOS-declared devices first, then a static heuristic list unless probing is skipped. External monitor presence augments thermal data but is inherently platform-specific and probe-order-sensitive.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/nv40.c`
- Purpose: NV40-era thermal sensor and PWM control implementation with old/new sensor style split.
- Important symbols/deps: `nv40_sensor_style()`, `nv40_sensor_setup()`, `nv40_temp_get()`, `nv40_fan_pwm_*()`, `nv40_therm_intr()`.
- Integration/risk/study notes: temperature conversion depends on BIOS slope/offset coefficients and refuses to operate when they are unset. PWM control supports only GPIO lines 2 and 9, which is a common portability risk.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/nv50.c`
- Purpose: NV50-family thermal/PWM implementation.
- Important symbols/deps: `pwm_info()`, `nv50_fan_pwm_*()`, `nv50_sensor_setup()`, `nv50_temp_get()`, `nv50_therm`.
- Integration/risk/study notes: PWM source-clock computation varies with chipset and clock-source selection bits. Temperature path is BIOS-calibrated like NV40, and alarms still use polling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/priv.h`
- Purpose: private thermal subsystem declarations.
- Important symbols/deps: defines `struct nvkm_fan`, `struct nvkm_therm_func`, constructors, fan/sensor helpers, and exported per-generation utility hooks.
- Integration/risk/study notes: this header explains the layering: generic core + fan/sensor helpers + chip-provided function hooks. It is the best entry point for reading the thermal subsystem.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/temp.c`
- Purpose: generic threshold state machine, temperature defaults, polling alarm implementation, and emergency-event dispatch.
- Important symbols/deps: `nvkm_therm_sensor_event()`, `nvkm_therm_program_alarms_polling()`, `alarm_timer_callback()`, threshold state getters/setters.
- Integration/risk/study notes: rising/falling threshold transitions can trigger fan boost, downclock, pause, or orderly poweroff. Polling path runs every second, so reaction latency is intentionally coarse unless hardware IRQ thresholds exist.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/timer/Kbuild`
- Purpose: build manifest for timer subdevice implementations.
- Important symbols/deps: includes common base and chipset variants `nv04`, `nv40`, `nv41`, `gk20a`.
- Integration/risk/study notes: shows that later Tegra GK20A still reuses NV04 timer mechanics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/timer/base.c`
- Purpose: generic timer core with wait helpers, alarm queueing/rescheduling, subdev init/fini, and callback dispatch.
- Important symbols/deps: `nvkm_timer_wait_test/init()`, `nvkm_timer_alarm_trigger()`, `nvkm_timer_alarm()`, `nvkm_timer_new_()`.
- Integration/risk/study notes: alarms are kept in timestamp order under a spinlock, then executed lockless. Correctness depends on the list insertion logic and on hardware `read()` being monotonic; stalled timers are fatal-logged after repeated unchanged reads.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/timer/gk20a.c`
- Purpose: GK20A timer binding file.
- Important symbols/deps: `gk20a_timer` simply points to `nv04_timer_*` operations.
- Integration/risk/study notes: confirms no Tegra-specific timer programming difference in this visible subset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/timer/nv04.c`
- Purpose: baseline PTIMER implementation: program numerator/denominator, read time, arm/disarm alarms, and handle timer IRQs.
- Important symbols/deps: `nv04_timer_time/read/alarm_init/alarm_fini/intr/init`, registers from `regsnv04.h`.
- Integration/risk/study notes: init computes a ratio targeting ~31.25 MHz for nanosecond-ish timestamps, but `f` is hard-coded `0` and falls back to existing register values with a warning. Many later chips inherit this behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/timer/nv40.c`
- Purpose: NV40 timer variant with the same mechanics as NV04 but separate init hook.
- Important symbols/deps: only `nv40_timer_init()` differs, but still leaves `f = 0` and reuses existing register values if unknown.
- Integration/risk/study notes: largely a copy of NV04 init; good candidate for historical cleanup if broader context allowed.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/timer/nv41.c`
- Purpose: NV41 timer variant with explicit crystal-based multiplier programming.
- Important symbols/deps: `nv41_timer_init()` computes multiplier `m` from `device->crystal`, writes `0x009220`, and sets timer numerator/denominator.
- Integration/risk/study notes: unlike NV04/NV40, this one derives a concrete input clock. Accuracy of timer/alarm behavior depends on this multiplier math and crystal reporting.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/timer/priv.h`
- Purpose: private timer declarations.
- Important symbols/deps: defines `struct nvkm_timer_func`, constructor, alarm trigger helper, and NV04 shared timer routines.
- Integration/risk/study notes: clear separation between hardware hooks and generic queue logic from `base.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/timer/regsnv04.h`
- Purpose: PTIMER register address constants for NV04-style timers.
- Important symbols/deps: interrupt, enable, numerator/denominator, time hi/lo, and alarm registers.
- Integration/risk/study notes: ABI-critical for all NV04-derived timer backends in this subset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/top/Kbuild`
- Purpose: build manifest for TOP (engine topology) subdevice.
- Important symbols/deps: includes common base plus `gk104` and `ga100` parsers.
- Integration/risk/study notes: indicates topology parsing is generation-specific and not universal across all chips.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/top/base.c`
- Purpose: generic topology-device list management and lookup helpers.
- Important symbols/deps: `nvkm_top_device_new()`, `nvkm_top_addr/reset/intr_mask/fault_id/fault()`, `nvkm_top_parse()`, `nvkm_top_new_()`.
- Integration/risk/study notes: parsers populate `top->device`; consumers query addresses/reset bits/fault mappings later. `nvkm_top_parse()` is lazy and idempotent if the list is already populated.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/top/ga100.c`
- Purpose: GA100 topology table parser for a different MMIO encoding than GK104.
- Important symbols/deps: `ga100_top_parse()` reads records from `0x022800`, decodes multi-word entries, maps numeric engine types to `NVKM_*` subdev/engine IDs, and honors GSP ownership gating.
- Integration/risk/study notes: parser assumes a fixed three-word-ish record cadence and ignores unknown type codes. Any hardware spec drift breaks engine discovery, reset, or fault routing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/top/gk104.c`
- Purpose: GK104 topology parser for the older `0x022700` table format.
- Important symbols/deps: `gk104_top_parse()` handles `NOT_VALID`, `DATA`, `ENUM`, and `ENGINE_TYPE` records and maps them to NVKM engine IDs.
- Integration/risk/study notes: record assembly depends on high-bit continuation and low-bit record tags. Unknown types are tolerated but remain unmapped as `NVKM_SUBDEV_NR`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/top/priv.h`
- Purpose: private TOP declarations.
- Important symbols/deps: `struct nvkm_top_func { parse }`, constructor declaration, `nvkm_top_device_new()`.
- Integration/risk/study notes: topology support is parser-driven; this header is intentionally minimal.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/Kbuild`
- Purpose: build manifest for VFN/usermode doorbell subdevice support.
- Important symbols/deps: includes base, user object, Volta/Turing/Ampere variants, and `r535` GSP-RM adapter.
- Integration/risk/study notes: presence of both hardware-native and RM-mediated implementations signals a split control path depending on firmware ownership.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/base.c`
- Purpose: generic VFN constructor and subdev skeleton.
- Important symbols/deps: `nvkm_vfn_new_()` allocates the object, computes private/user BAR offsets, optionally registers an interrupt tree, and exposes `nvkm_uvfn_new` as the user object ctor.
- Integration/risk/study notes: VFN is mostly a mapping/interrupt wrapper; correctness depends on the per-chip `user.addr/size` and interrupt description tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/ga100.c`
- Purpose: GA100 VFN descriptor with Ampere usermode class and interrupt routing data.
- Important symbols/deps: `ga100_vfn_intrs[]`, `ga100_vfn`, `ga100_vfn_new()`; can switch to `r535_vfn_new()` when GSP RM is active.
- Integration/risk/study notes: this file documents which subdevices are surfaced through VFN interrupts on GA100. GSP path replaces hardware class info dynamically.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/gv100.c`
- Purpose: minimal GV100 VFN descriptor.
- Important symbols/deps: `gv100_vfn` only specifies usermode aperture offset/size and `VOLTA_USERMODE_A` class.
- Integration/risk/study notes: no interrupt support is declared here, so usage is primarily BAR mapping for usermode access.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/priv.h`
- Purpose: private VFN declarations.
- Important symbols/deps: `struct nvkm_vfn_func`, constructors, exported `tu102_vfn_intr`, `r535_vfn_new()`, and `nvkm_uvfn_new()`.
- Integration/risk/study notes: the per-chip function object primarily declares interrupt behavior and user aperture/class metadata.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/r535.c`
- Purpose: GSP-RM-backed VFN adapter that synthesizes VFN metadata from RM GPU descriptors.
- Important symbols/deps: `r535_vfn_new()`, `r535_vfn_dtor()`, `gpu->usermode.class` from `rm/gpu.h`.
- Integration/risk/study notes: allocates a mutable `nvkm_vfn_func` copy at runtime and frees it via custom dtor. This avoids compile-time class IDs when RM owns the device.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/tu102.c`
- Purpose: TU102 VFN interrupt controller implementation plus Turing usermode aperture descriptor.
- Important symbols/deps: `tu102_vfn_intr_*()` methods, exported `tu102_vfn_intr`, `tu102_vfn`, `tu102_vfn_new()`.
- Integration/risk/study notes: interrupt handling uses per-leaf reset/allow/block registers and top-level pending fanout from `0x1600`. `tu102_vfn_new()` mirrors GA100 by switching to `r535_vfn_new()` under GSP RM.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/uvfn.c`
- Purpose: user-facing NVKM object that maps the VFN user aperture into client space.
- Important symbols/deps: `struct nvkm_uvfn`, `nvkm_uvfn_map()`, `nvkm_uvfn_new()`.
- Integration/risk/study notes: map operation returns BAR0-based IO mapping with size from `vfn->func->user.size`. Object creation rejects any nonzero constructor args, so the ABI is intentionally minimal.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/Kbuild`
- Purpose: build manifest for voltage control subsystem.
- Important symbols/deps: includes common base/GPIO helpers plus per-generation backends from NV40 through GM20B.
- Integration/risk/study notes: like therm, this splits into generic policy/parsing and small hardware-specific backends.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/base.c`
- Purpose: generic voltage mapping, VID table parsing, BIOS CVB/VMAP interpretation, and subdev lifecycle.
- Important symbols/deps: `nvkm_volt_get/set`, `nvkm_volt_map_min/map`, `nvkm_volt_set_id`, `nvkm_volt_parse_bios()`, `nvkm_volt_ctor/new_()`.
- Integration/risk/study notes: this is the policy core for translating BIOS IDs or speedo/temp models into microvolts. Risks are concentrated in BIOS parsing assumptions and in choosing the “best” supported VID not below requested voltage.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gf100.c`
- Purpose: GF100 voltage backend using GPIO VID lines and fuse-derived speedo.
- Important symbols/deps: `gf100_volt_speedo_read()`, `gf100_volt_oneinit()`, `gf100_volt` function table, `gf100_volt_new()`.
- Integration/risk/study notes: one-time init warns when speedo is unavailable, effectively disabling meaningful voltage scaling. Actual set/get operations are delegated to generic GPIO VID helpers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gf117.c`
- Purpose: GF117 voltage backend, same model as GF100 but different fuse offset.
- Important symbols/deps: `gf117_volt_speedo_read()` reads fuse `0x3a8`; reuses `gf100_volt_oneinit`.
- Integration/risk/study notes: another minimal-delta generation file.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gk104.c`
- Purpose: GK104 voltage backend supporting either PWM-based analog control or GPIO VID control depending on BIOS/GPIO data.
- Important symbols/deps: `struct gk104_volt`, `gk104_volt_get/set()`, `gk104_volt_speedo_read()`, `gk104_volt_new()`, dual function tables `gk104_volt_pwm/gpio`.
- Integration/risk/study notes: constructor dynamically chooses mode and logs mismatches between BIOS voltage type and GPIO availability. PWM mode writes raw divisor/duty registers, so unit conversion correctness matters.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gk20a.c`
- Purpose: Tegra GK20A voltage backend using regulator APIs and CVB coefficient tables instead of MMIO/GPIO VID control.
- Important symbols/deps: `gk20a_cvb_coef[]`, CVB helper math, `gk20a_volt_vid_get/set()`, `gk20a_volt_set_id()`, `gk20a_volt_ctor/new()`.
- Integration/risk/study notes: voltage table entries are synthesized from GPU speedo and CVB coefficients at construction time. This is a fundamentally different integration path from desktop GPUs: Linux regulator instead of direct hardware VID lines.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gk20a.h`
- Purpose: shared Tegra voltage data structures and constructor declaration.
- Important symbols/deps: `struct cvb_coef`, `struct gk20a_volt { base, regulator *vdd }`, `gk20a_volt_ctor()`.
- Integration/risk/study notes: header exists to let GM20B reuse GK20A regulator/CVB infrastructure with different coefficient tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gm20b.c`
- Purpose: GM20B Tegra voltage backend choosing between two CVB tables and per-speedo minimum voltages.
- Important symbols/deps: `gm20b_cvb_coef[]`, `gm20b_na_cvb_coef[]`, `speedo_to_vmin[]`, `gm20b_volt_new()`.
- Integration/risk/study notes: constructor selects coefficient family from `gpu_speedo_id`; invalid IDs fail early. Voltage policy is entirely data-driven here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gpio.c`
- Purpose: generic GPIO VID-line helpers.
- Important symbols/deps: `nvkm_voltgpio_get/set/init()`, static GPIO tag map `VID0..VID7`.
- Integration/risk/study notes: `nvkm_voltgpio_init()` masks out VID bits that lack valid GPIO metadata instead of failing hard, matching observed vendor behavior on some boards.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/nv40.c`
- Purpose: simple NV40 voltage backend using GPIO VID helpers only.
- Important symbols/deps: `nv40_volt` function table, `nv40_volt_new()`.
- Integration/risk/study notes: no speedo or analog voltage mapping support; relies entirely on BIOS-derived VID table plus GPIO wiring.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/priv.h`
- Purpose: private voltage subsystem declarations.
- Important symbols/deps: `struct nvkm_volt_func`, constructors, GPIO/PWM helper declarations, `gf100_volt_oneinit()`.
- Integration/risk/study notes: outlines the supported backend styles: direct voltage, VID GPIO, PWM, custom `set_id`, and speedo read hooks.

## `sources/bpf-next/drivers/gpu/drm/nova/Kconfig`
- Purpose: Kconfig entry for the experimental Rust-based Nova DRM driver.
- Important symbols/deps: `config DRM_NOVA` depends on `64BIT`, built-in DRM, PCI, Rust; selects `AUXILIARY_BUS` and `NOVA_CORE`.
- Integration/risk/study notes: help text explicitly says work-in-progress and GSP-based only. Build is disabled by default.

## `sources/bpf-next/drivers/gpu/drm/nova/Makefile`
- Purpose: build glue for Nova.
- Important symbols/deps: `obj-$(CONFIG_DRM_NOVA) += nova.o`.
- Integration/risk/study notes: the Rust module compiles into a single top-level `nova.o` unit.

## `sources/bpf-next/drivers/gpu/drm/nova/driver.rs`
- Purpose: Nova’s auxiliary-bus DRM driver registration and ioctl table.
- Important symbols/deps: `NovaDriver`, `NovaDevice`, `NovaData`, `INFO`, auxiliary ID table for `NovaCore`/`nova-drm`, `drm::Driver` impl with `NOVA_GETPARAM`, `NOVA_GEM_CREATE`, `NOVA_GEM_INFO`.
- Integration/risk/study notes: probe creates a DRM device bound to an auxiliary device and registers it as foreign-owned. Functionality is intentionally minimal: driver object, file type, and GEM object type only.

## `sources/bpf-next/drivers/gpu/drm/nova/file.rs`
- Purpose: DRM file hooks and Nova ioctl implementations.
- Important symbols/deps: `File::get_param()`, `gem_create()`, `gem_info()`, and `DriverFile::open()`.
- Integration/risk/study notes: current ABI is tiny: query VRAM BAR size from PCI BAR1, create page-aligned GEM objects, and query GEM size. Unsupported params return `EINVAL`; no authentication or memory placement policy beyond GEM object allocation is visible here.

## `sources/bpf-next/drivers/gpu/drm/nova/gem.rs`
- Purpose: Nova GEM driver object definition and thin helpers around kernel DRM GEM APIs.
- Important symbols/deps: empty `NovaObject` driver data, `NovaObject::new()`, `lookup_handle()`, `gem::DriverObject` impl.
- Integration/risk/study notes: size `0` is rejected and all allocations are page-aligned before calling `gem::Object::new()`. No backing-storage policy is shown in this subset, so this is currently metadata-only driver state.

## `sources/bpf-next/drivers/gpu/drm/nova/nova.rs`
- Purpose: Rust module entry point for Nova.
- Important symbols/deps: declares `driver`, `file`, `gem` modules and registers `NovaDriver` via `kernel::module_auxiliary_driver!`.
- Integration/risk/study notes: module metadata uses name `"Nova"` while DRM info uses lowercase `"nova"`; harmless but worth noting when tracing logs/module names.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/Kconfig`
- Purpose: Kconfig for OMAP DRM and its DSS feature matrix.
- Important symbols/deps: `DRM_OMAP` plus numerous subordinate options for debug, debugfs, IRQ stats, DPI/VENC/HDMI/SDI/DSI, timing constraints, and a VENC reset sleep quirk.
- Integration/risk/study notes: this file is the primary configuration surface for OMAP display pipeline composition. Several features default on/off based on SoC generation and testing expectations.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/Makefile`
- Purpose: build manifest for OMAP DRM core and DSS components.
- Important symbols/deps: `omapdrm-y` aggregates core DRM files and DSS blocks; conditionally adds fbdev, DPI/VENC/SDI/DSI/HDMI pieces; enables `-DDEBUG` under `CONFIG_OMAP2_DSS_DEBUG`.
- Integration/risk/study notes: good map of subsystem boundaries: generic DRM glue vs DSS hardware blocks.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/base.c`
- Purpose: OMAP DSS core device/component registry and graph-walking logic.
- Important symbols/deps: global `omapdss_devices_list`, `omapdss_device_register/unregister/get/put/find_device_by_node/next_output/connect/disconnect`, component graph walkers `omapdss_walk_device()`, `omapdss_gather_components()`, `omapdss_stack_is_ready()`.
- Integration/risk/study notes: this file glues DT graph discovery to runtime component readiness. It mixes list-based device tracking with OF graph traversal, so lifecycle/refcount correctness and avoiding duplicate traversal are the main study areas.
