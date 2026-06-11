## `sources/bpf-next/drivers/devfreq/devfreq-event.c`
- Core `devfreq-event` framework: registers `struct devfreq_event_dev` objects in a global class/list, exposes enable/disable/set/get/reset helpers, and resolves providers from DT phandles via `devfreq_event_get_edev_by_phandle()` / `_count()`.
- Important symbols: `devfreq_event_enable_edev()` / `disable_edev()` maintain `enable_count` under `edev->lock`; `devfreq_event_add_edev()` validates mandatory ops (`set_event`, `get_event`), registers a class device named `eventN`, and publishes read-only sysfs attrs `name` and `enable_count`; managed wrappers use devres.
- Integration/risk notes: consumers must balance enable/disable and only call event ops while enabled; lookup falls back from parent OF node match to `desc->name`, so naming consistency matters; teardown warns on nonzero `enable_count` but still unregisters, so misuse can hide lifetime bugs.

## `sources/bpf-next/drivers/devfreq/devfreq.c`
- Main devfreq core: owns governor/device registries, OPP/QoS-constrained frequency selection, monitoring workqueue, suspend/resume paths, sysfs/debugfs surfaces, transition notifier chains, and helper APIs (`devfreq_add_device()`, `devfreq_recommended_opp()`, notifier registration).
- Important mechanics: `devfreq_get_freq_range()` merges freq-table bounds, PM QoS, and OPP scaling limits; `devfreq_set_target()` emits PRE/POST transition notifications and tracepoints, updates stats, and tracks `previous_freq`/`resume_freq`; monitor helpers schedule delayed or deferrable work unless governor is `IRQ_DRIVEN`.
- Integration/risk notes: most core paths require `devfreq->lock` or `devfreq_list_lock`; governor switching and sysfs writes are serialized globally; error unwinding in `devfreq_add_device()` relies on `devfreq_remove_device()`/release callbacks, so partially initialized QoS/notifier state is a key review area; user-visible ABI includes sysfs attrs like `governor`, `min_freq`, `max_freq`, `trans_stat`, `polling_interval`, `timer`, plus debugfs `devfreq_summary`.

## `sources/bpf-next/drivers/devfreq/event/Kconfig`
- Kconfig entry point for event providers: `PM_DEVFREQ_EVENT` enables the framework conceptually for raw utilization/bandwidth/latency event sources used by governors or other subsystems.
- Provider options are SoC-specific modules: `DEVFREQ_EVENT_EXYNOS_NOCP`, `DEVFREQ_EVENT_EXYNOS_PPMU`, `DEVFREQ_EVENT_ROCKCHIP_DFI`; Exynos variants select `PM_OPP`, NoCP also selects `REGMAP_MMIO`.
- Study note: dependency surface is minimal and DT/platform-specific; this file defines what event backends can exist but not the core framework symbol itself.

## `sources/bpf-next/drivers/devfreq/event/Makefile`
- Build glue for event providers: conditionally compiles `exynos-nocp.o`, `exynos-ppmu.o`, and `rockchip-dfi.o` from the Kconfig symbols above.
- Integration role: no shared library object here; provider modules plug into the generic `devfreq-event` core through exported registration APIs.
- Risk note: object list implies each backend is independently optional, so consumer drivers must tolerate probe deferral or missing providers.

## `sources/bpf-next/drivers/devfreq/event/exynos-nocp.c`
- Exynos NoC Probe backend: wraps MMIO/register programming behind `devfreq_event_ops` to expose bandwidth-like counters through one `devfreq_event_dev`.
- Important symbols: `exynos_nocp_set_event()` programs counter sources/alarm modes and enables measurement via regmap; `exynos_nocp_get_event()` reads four counters and combines pairs into 32-bit `load_count`/`total_count`; DT probe maps registers, optionally gets `nocp` clock, and names the event from `np->full_name`.
- Integration/risk notes: only `.set_event` and `.get_event` are implemented, so enable/disable is clock/probe managed rather than per-sample; counter packing assumes specific counter chaining semantics from the hardware registers; errors attempt a partial reset by clearing `STATEN`.

## `sources/bpf-next/drivers/devfreq/event/exynos-nocp.h`
- Register/mask header for Exynos NoC Probe: defines offsets for control, period/alarm, and four counters plus bitfields for event source and alarm mode programming.
- Important configuration constants: `NOCP_CNT_SRC_INTEVENT_*` select monitored signal types (`BYTE`, `CYCLE`, `CHAIN`, etc.); `NOCP_MAIN_CTL_*` and `NOCP_CFG_CTL_*` gate probe enablement.
- Study note: ABI between `exynos-nocp.c` and hardware is entirely encoded here; review of counter-combine logic depends on understanding these chained counter definitions.

## `sources/bpf-next/drivers/devfreq/event/exynos-ppmu.c`
- Exynos PPMU backend: creates multiple `devfreq_event_dev` instances per DT `events` child node, supporting both legacy PPMU and PPMU v2 register layouts.
- Important symbols: event-name lookup is driven by the static `ppmu_events[]` table and `exynos_ppmu_find_ppmu_id()`; v1/v2 op tables implement `disable`, `set_event`, `get_event`; `of_get_devfreq_events()` builds per-event descriptors from DT `event-name` and optional `event-data-type`, otherwise installs sensible RO/WO data-count defaults.
- Integration/risk notes: multiple logical events share one regmap/hardware block, so concurrent consumers can interfere through shared enable/reset state; unsupported DT child names are warned and skipped, reducing `j` below `num_events`; counter width handling differs for channel 3 between v1 and v2 and is a likely portability bug surface.

## `sources/bpf-next/drivers/devfreq/event/exynos-ppmu.h`
- Hardware header for Exynos PPMU v1.1 and v2.0: declares counter IDs, event type enums, register offsets, PMNC bit definitions, and address macros like `PPMU_PMNCT(x)` / `PPMU_V2_CH_EVx_TYPE(x)`.
- Important configuration: v1 defaults include `PPMU_RO_DATA_CNT`/`PPMU_WO_DATA_CNT`; v2 uses different event encodings such as `PPMU_V2_EVT3_RW_DATA_CNT` and different register map locations.
- Study note: duplicated PMNC mask definitions for v1/v2 signal shared semantics; driver correctness around reset/enable sequences is tightly coupled to these constants.

## `sources/bpf-next/drivers/devfreq/event/rockchip-dfi.c`
- Rockchip DFI backend: serves both as a `devfreq-event` provider for DDR load and, under `CONFIG_PERF_EVENTS`, as a custom PMU exporting per-channel DDR read/write/byte/cycle counters through perf.
- Important symbols: `rockchip_dfi_enable()/disable()` manage shared hardware usecount and clocking; `rockchip_dfi_get_event()` computes deltas from `last_event_count` and reports the busiest channel; SoC init hooks (`rk3399_dfi_init`, `rk3568_dfi_init`, `rk3588_dfi_init`) derive DDR type, channel mask, bus width, stride, LPDDR5 mode, and multiplier from PMU GRF registers.
- Integration/risk notes: one logical `devfreq_event_dev` collapses multi-channel data to the busiest channel, while perf exposes richer totals; LPDDR5 DDRMON versions `>= 0x40` are explicitly unsupported; perf-side concurrency is handled with `seqlock_t` and hrtimer sampling, so count rollover and active-event lifetime deserve attention.

## `sources/bpf-next/drivers/devfreq/exynos-bus.c`
- Exynos generic bus DVFS driver: consumes one or more `devfreq-event` providers, scales bus rate via OPP, and optionally exposes an interconnect child device; supports both `simple_ondemand` and `passive` governor modes depending on whether a parent `devfreq` phandle exists.
- Important symbols: macro-generated `exynos_bus_enable_edev`/`disable_edev`/`set_event`; `exynos_bus_get_dev_status()` uses the maximum load among attached event devices and applies `ratio` saturation scaling; `exynos_bus_target()` resolves an OPP then calls `dev_pm_opp_set_rate()`.
- Integration/risk notes: parent mode requires regulators and `devfreq-events` phandles, passive mode requires another devfreq instance from DT; busy-time calculation is heuristic (`load_count * 100 / ratio`) rather than normalized by `total_count`; probe error paths must unwind OPP/regulator state and can defer if event providers are not yet registered.

## `sources/bpf-next/drivers/devfreq/governor_passive.c`
- Passive governor: maps a child devfreq’s target rate from either a parent devfreq transition stream or CPUFreq state, using required-OPP translation when available and interpolation otherwise.
- Important symbols: `devfreq_passive_data` is expected to carry `parent`, `parent_type`, optional custom `get_target_freq`; CPUFreq mode keeps per-policy `devfreq_cpu_data` with cached opp table/min/max/current and updates on `CPUFREQ_POSTCHANGE`; devfreq-parent mode registers on `DEVFREQ_TRANSITION_NOTIFIER` and updates on PRE/POST depending on direction.
- Integration/risk notes: CPU interpolation divides by `(cpu_max - cpu_min)` without local guard, so degenerate policies would be problematic; required-OPP translation is preferred and preserves cross-domain mapping; governor is `IMMUTABLE`, so sysfs governor switching is blocked once attached.

## `sources/bpf-next/drivers/devfreq/governor_performance.c`
- Minimal governor forcing maximum frequency by returning `DEVFREQ_MAX_FREQ` from `get_target_freq`.
- On `DEVFREQ_GOV_START`, it immediately calls `update_devfreq()` under `devfreq->lock`; no polling, suspend, or extra sysfs state exists.
- Study note: simple reference governor and useful baseline for drivers like HiSilicon uncore that want a fixed OS-controlled maximum.

## `sources/bpf-next/drivers/devfreq/governor_powersave.c`
- Minimal governor forcing minimum frequency by returning `DEVFREQ_MIN_FREQ`.
- Handler mirrors performance governor: only `DEVFREQ_GOV_START` triggers an immediate `update_devfreq()`.
- Study note: another reference governor with no private state; behavior depends entirely on core min/max constraint resolution.

## `sources/bpf-next/drivers/devfreq/governor_simpleondemand.c`
- Polling governor implementing load-based scaling from `devfreq_dev_status`: pushes to max when utilization crosses `upthreshold`, holds near hysteresis band, otherwise derives a proportional target.
- Important symbols: defaults `DFSO_UPTHRESHOLD=90`, `DFSO_DOWNDIFFERENTIAL=5`; optional `struct devfreq_simple_ondemand_data` overrides thresholds; event handler delegates monitor lifecycle and interval changes to core helpers.
- Integration/risk notes: arithmetic rescales very large `busy_time`/`total_time` to avoid overflow; final formula uses `dfso_upthreshold - dfso_downdifferential / 2` without extra parentheses, so review intended precedence carefully; governor exposes `polling_interval` and `timer` sysfs attrs via core.

## `sources/bpf-next/drivers/devfreq/governor_userspace.c`
- Userspace governor: stores a user-requested frequency in `governor_data` and applies it through `update_devfreq()` when `set_freq` sysfs is written.
- Important symbols: `struct userspace_data { user_frequency, valid }`; `userspace_init()` allocates state and creates a governor-specific sysfs group named `userspace/set_freq`; `devfreq_userspace_func()` falls back to `previous_freq` until a user value is marked valid.
- Integration/risk notes: locking is local to `devfreq->lock`; sysfs teardown handles the post-`device_del()` case by checking `kobj.sd`; no validation beyond numeric parsing is done here, so the core target path and OPP layer enforce actual bounds.

## `sources/bpf-next/drivers/devfreq/hisi_uncore_freq.c`
- HiSilicon uncore frequency driver: ACPI/PCC-backed devfreq domain that queries firmware for capabilities, operating mode, and platform frequencies, then drives rate changes with PCC mailbox commands instead of direct clocks/regulators.
- Important symbols: `hisi_uncore_cmd_send()` serializes access to PCC shared memory, enforces minimum turnaround time, rings the mailbox, polls for completion/error, and copies back `u32` payloads; probe builds dynamic OPPs from firmware (`GET_PLAT_FREQ_NUM/BY_IDX`), optionally registers a pseudo `hisi_platform` governor for firmware-controlled mode, and exposes `related_cpus` sysfs.
- Integration/risk notes: command ABI is firmware-specific and frequency units are MHz over PCC but Hz in devfreq; global `hisi_platform_gov_usage` reference-counts one shared governor across devices; `related-package` / `related-cluster` parsing depends on firmware properties and falls back only from `-EINVAL`.

## `sources/bpf-next/drivers/devfreq/imx-bus.c`
- Generic i.MX bus devfreq driver: uses OPP-based rate changes on a bus clock, exports current clock rate, and defaults to the `userspace` governor.
- Important symbols: `imx_bus_target()` picks an OPP then calls `dev_pm_opp_set_rate()`; `imx_bus_init_icc()` optionally spawns a matching interconnect provider child based on the compatible’s associated driver name; `imx_bus_exit()` removes OPP table and unregisters that child.
- Integration/risk notes: clock is intentionally not explicitly enabled because some side buses may stay off; absence of active monitoring means policy is entirely userspace-driven unless governor is changed later; ICC registration errors are nonfatal only in the sense they unwind probe.

## `sources/bpf-next/drivers/devfreq/imx8m-ddrc.c`
- i.MX8M DDRC frequency driver: coordinates TF-A/firmware-driven DRAM DVFS with Linux clock tree updates, matching firmware-reported frequency metadata to DT OPPs and exposing the domain through `userspace` governor.
- Important symbols: firmware API is `IMX_SIP_DDR_DVFS`; `imx8m_ddrc_init_freq_info()` collects up to four entries with target rate and mux-parent indices; `imx8m_ddrc_set_freq()` pre-enables new mux parents, invokes the SMC switch, updates clk parents afterwards, and refreshes PLL rate cache.
- Integration/risk notes: DT OPPs unsupported by firmware are disabled at probe; frequency matching tolerates slight MT/s rounding differences; parent-index validation is strict, and failures after SMC can leave firmware-switched clocks with Linux only partially updated, so post-switch readback is critical.

## `sources/bpf-next/drivers/devfreq/mtk-cci-devfreq.c`
- MediaTek CCI devfreq driver: passive child of CPUFreq that maps CPU policy changes to CCI clock OPPs while managing one or two regulators with platform-specific voltage tracking constraints.
- Important symbols: `mtk_ccifreq_set_voltage()` enforces SRAM/PROC delta windows iteratively using `min_volt_shift` and `max_volt_shift`; `mtk_ccifreq_target()` raises voltage first when scaling up, temporarily reparents `cci_clk` to an intermediate source, retunes the PLL, then scales voltage down if possible; an OPP notifier reapplies voltage when the current OPP’s voltage is adjusted.
- Integration/risk notes: passive mode uses `CPUFREQ_PARENT_DEV`, so correct CPU opp tables and policies are prerequisites; rollback paths try to restore previous voltage and parent but hardware/clock errors mid-sequence remain sensitive; `devfreq_recommended_opp()` is called with `flags=1`, implicitly relying on numeric constant semantics instead of named flag.

## `sources/bpf-next/drivers/devfreq/rk3399_dmc.c`
- RK3399 DMC devfreq driver: combines a Rockchip devfreq-event source with regulator/clock control and secure monitor calls to scale DRAM frequency under `simple_ondemand`.
- Important symbols: `rk3399_dmcfreq_target()` resolves OPP, blocks PMU transitions, computes DDR idle/ODT timing arguments, optionally programs them through `ROCKCHIP_SIP_CONFIG_DRAM_SET_ODT_PD`, then sequences voltage/frequency updates and verifies resulting clock rate; status comes directly from `devfreq_event_get_event()`.
- Integration/risk notes: event device is mandatory and enabled for the driver lifetime except suspend; optional PMU syscon determines DDR type and ODT disable thresholds; secure monitor interactions and clock-rate verification are central failure points, and some OF properties are optional bounds rather than hard requirements.

## `sources/bpf-next/drivers/devfreq/sun8i-a33-mbus.c`
- Allwinner MBUS/DRAM devfreq driver: constructs a dynamic OPP table from allowable DRAM dividers, monitors peak MBUS bandwidth via PMU counters, and performs hardware MDFS transitions directly when `simple_ondemand` changes DDR rate.
- Important symbols: `sun8i_a33_mbus_set_dram_freq()` updates refresh timing, ODT state, self-refresh/VTF settings, triggers MDFS, and restarts PMU counters; `sun8i_a33_mbus_get_dram_status()` reports peak bandwidth against a computed nominal bandwidth; variant data constrains divider range and ODT threshold.
- Integration/risk notes: the driver locks both DRAM and MBUS clock rates exclusively to keep measurement math valid; OPPs are dynamic and removed on exit; suspend/resume only manage the bus clock, while device removal restores the initial DRAM frequency explicitly.

## `sources/bpf-next/drivers/devfreq/tegra30-devfreq.c`
- Tegra ACTMON-based devfreq driver plus custom immutable governor `tegra_actmon`: uses hardware activity monitors and optional CPUFreq influence to derive EMC targets, while exposing the domain as a devfreq cooling device.
- Important symbols: per-device configs define register offsets, watermark thresholds, and CPU-dependency behavior for `MCALL` and `MCCPU`; ISR updates average counts and boost state on watermark interrupts, then `tegra_governor_get_target()` chooses the max target across devices; probe installs an OPP config with `supported_hw`, skips clock programming in generic OPP code, and registers the custom governor devm-managed.
- Integration/risk notes: units are mixed internally in kHz and converted back to Hz for devfreq core; governor start/stop dynamically registers clk and cpufreq notifiers and enables the IRQ, so lifecycle bugs can surface around suspend or interval changes; ACTMON thresholds are derived from current EMC rate, making notifier correctness essential to avoid spurious boosting.
