## `sources/bpf-next/drivers/cpufreq/cpufreq.c`
- Purpose: cpufreq core. It owns global driver/governor registration, policy lifecycle, sysfs exposure, frequency transition notification, suspend/resume handling, boost control, hotplug integration, and policy/governor switching.
- Important symbols: `cpufreq_driver`, per-CPU `cpufreq_cpu_data`, `cpufreq_policy_list`, `cpufreq_governor_list`, `cpufreq_register_driver()`, `cpufreq_unregister_driver()`, `cpufreq_set_policy()`, `__cpufreq_driver_target()`, `cpufreq_freq_transition_begin/end()`, `cpufreq_enable_fast_switch()`, `cpufreq_register_notifier()`, `cpufreq_update_policy()`, `cpufreq_boost_trigger_state()`.
- Sysfs/config role: defines global and per-policy attributes like `boost`, `scaling_*`, `cpuinfo_*`, `affected_cpus`, `related_cpus`; uses `kobject`/`sysfs_ops` and dynamically adds driver/freq-table-specific files.
- Dependencies: driver callbacks in `struct cpufreq_driver`, governor callbacks in `struct cpufreq_governor`, freq QoS, CPU hotplug (`cpuhp`), scheduler hooks (`arch_set_freq_scale`, EAS readiness), transition/policy notifier chains, cpufreq stats, thermal cooling, tracepoints.
- Integration role: every driver/governor in this subset plugs into this file. Drivers call `cpufreq_register_driver()`, governors call registration helpers, sysfs writes funnel into `cpufreq_set_policy()` or governor `store_setspeed`, and transition helpers wrap hardware changes for notifier/stats/scheduler updates.
- Risks: heavy concurrency surface. Locking spans `cpufreq_driver_lock`, per-policy `rwsem`, transition spinlock/waitqueue, global governor/fast-switch mutexes; mistakes here can deadlock or race hotplug/suspend. Fast-switch and transition notifiers are mutually constrained. Error unwinding in policy online/offline paths is nontrivial.
- Study notes: follow one end-to-end flow: driver registration -> `cpufreq_online()` -> `cpufreq_policy_online()` -> `cpufreq_init_policy()` -> governor start. Then trace a frequency change through `__cpufreq_driver_target()` and `cpufreq_freq_transition_begin/end()`.

## `sources/bpf-next/drivers/cpufreq/cpufreq_conservative.c`
- Purpose: demand-based “conservative” governor that changes frequency gradually in steps instead of jumping aggressively.
- Important symbols: `struct cs_policy_dbs_info`, `struct cs_dbs_tuners`, `cs_dbs_update()`, tunables `down_threshold`, `freq_step`, `sampling_down_factor`, `ignore_nice_load`.
- Control logic: reuses common DBS load accounting via `dbs_update()`. Increases requested frequency by one computed step when load exceeds `up_threshold`; decreases only after `sampling_down_factor` intervals and only if load drops below `down_threshold`.
- Dependencies: `cpufreq_governor.h`/common DBS engine, `__cpufreq_driver_target()`, governor sysfs attribute helpers/macros.
- Integration role: instantiates `struct dbs_governor cs_governor` with conservative-specific alloc/init/start/limits methods and common DBS wrapper callbacks. Can also provide `cpufreq_default_governor()` under Kconfig.
- Risks: `requested_freq` is governor-local state and must be reset on limit changes (`cs_limits()`) to avoid stale targets. `freq_step == 0` intentionally disables active scaling, which is easy to misread as misconfiguration.
- Study notes: compare with ondemand to see how both share the DBS framework but differ only in target computation and tunables.

## `sources/bpf-next/drivers/cpufreq/cpufreq_governor.c`
- Purpose: common implementation for demand-based switching governors (DBS family), handling load sampling, scheduler hooks, async work, shared tunables, and governor instance lifetime.
- Important symbols: per-CPU `cpu_dbs`, `struct dbs_data`, `struct policy_dbs_info`, `sampling_rate_store()`, `gov_update_cpu_data()`, `dbs_update()`, `cpufreq_dbs_governor_init/start/stop/limits/exit()`.
- Load path: scheduler `update_util` hooks trigger `dbs_update_util_handler()`, which rate-limits sampling and queues `irq_work` -> workqueue -> governor-specific `gov_dbs_update(policy)`.
- Dependencies: `linux/sched/cpufreq.h` hooks, idle/nice accounting via `get_cpu_idle_time()` and `kcpustat`, governor attribute-set infrastructure, per-policy update mutexes, core helpers like `cpufreq_policy_transition_delay_us()` and `cpufreq_policy_apply_limits()`.
- Integration role: shared substrate for `ondemand` and `conservative`. It centralizes the concurrency rules so individual governors mostly provide tuners and target-selection policy.
- Risks: several ordering comments are essential. `sample_delay_ns`, `last_sample_time`, `work_in_progress`, and `work_count` rely on barriers and atomic protocol; regressions here can cause duplicate work, stale delays, or missed samples on shared policies.
- Study notes: the most important function is `dbs_update()`, which computes max CPU load and special-cases wake-from-idle behavior to avoid underestimating bursty workloads.

## `sources/bpf-next/drivers/cpufreq/cpufreq_governor.h`
- Purpose: shared DBS governor ABI/header.
- Important symbols: `struct dbs_data`, `struct policy_dbs_info`, `struct cpu_dbs_info`, `struct dbs_governor`, helper macros `gov_show_one*`, `gov_attr_*`, `CPUFREQ_DBS_GOVERNOR_INITIALIZER`.
- Dependencies: cpufreq core types, scheduler cpufreq hooks, sysfs governor attribute machinery, irq_work/workqueue/atomic/mutex primitives.
- Integration role: defines the contract between generic DBS code and individual governors. `ondemand` and `conservative` extend `policy_dbs_info` with governor-specific state via embedding.
- Risks: the header encodes concurrency expectations in field layout/comments rather than type system. `policy->governor_data` is assumed to point to a governor-specific wrapper containing `policy_dbs_info` as the first-class embedded member.
- Study notes: understanding `dbs_governor` explains why governors only need a few callbacks; everything else comes from `CPUFREQ_DBS_GOVERNOR_INITIALIZER`.

## `sources/bpf-next/drivers/cpufreq/cpufreq_governor_attr_set.c`
- Purpose: shared sysfs attribute-set backing for governor tunables.
- Important symbols: `governor_sysfs_ops`, `gov_attr_set_init/get/put()`, `governor_show()`, `governor_store()`.
- Dependencies: `struct gov_attr_set`/`struct governor_attr` from cpufreq headers, kobject lifetime, per-attribute-set `update_lock`.
- Integration role: allows one tunables kobject to be shared across multiple policies or to be per-policy depending on driver/core policy. DBS governors plug this into `dbs_data->attr_set`.
- Risks: lifetime is reference-count-like but manual. `usage_count` gates writes and determines when `kobject_put()` happens; mispaired `get/put` would break sysfs lifetime. `governor_store()` returns `-EBUSY` once usage hits zero.
- Study notes: this file is small but central for understanding why governor tunables can be global on some platforms and per-policy on others.

## `sources/bpf-next/drivers/cpufreq/cpufreq_ondemand.c`
- Purpose: ondemand governor, a more aggressive DBS governor that ramps quickly to max or proportional load-based frequency.
- Important symbols: `generic_powersave_bias_target()`, `dbs_freq_increase()`, `od_update()`, `od_dbs_update()`, tunables `up_threshold`, `sampling_down_factor`, `ignore_nice_load`, `io_is_busy`, `powersave_bias`.
- Control logic: if load exceeds threshold, jump toward max and optionally stretch sampling interval via `rate_mult`; otherwise compute proportional `freq_next` between `cpuinfo.min_freq` and `cpuinfo.max_freq`. Optional `powersave_bias` alternates between high/low frequencies to approximate an average lower target.
- Dependencies: shared DBS core, `cpufreq_ondemand.h`, frequency tables for biasing, `tick_nohz_is_active()` to choose threshold defaults, external bias override hooks via `od_register_powersave_bias_handler()`.
- Integration role: packaged as `od_dbs_gov`; can be the default governor by Kconfig and offers exported hooks for arch/platform-specific powersave-bias behavior.
- Risks: bias mode introduces two-phase sampling (`OD_NORMAL_SAMPLE` / `OD_SUB_SAMPLE`) and delayed low-frequency follow-up, which is easy to break. Shared tunable updates intentionally take per-policy `update_mutex` to avoid inconsistent `rate_mult`.
- Study notes: unlike conservative, ondemand’s main heuristic is “go fast on high load, otherwise scale proportionally,” with optional frequency averaging through `freq_hi/freq_lo`.

## `sources/bpf-next/drivers/cpufreq/cpufreq_ondemand.h`
- Purpose: ondemand-specific DBS extensions and x86-specific default `io_is_busy` policy.
- Important symbols: `struct od_policy_dbs_info`, `struct od_dbs_tuners`, `to_dbs_info()`, `od_should_io_be_busy()`.
- Dependencies: common DBS header; on x86, `<asm/cpu_device_id.h>` and `boot_cpu_data`.
- Integration role: supplements the generic DBS structures used by `cpufreq_ondemand.c` with phase-tracking and powersave-bias state.
- Risks: `sample_type` is a bitfield flag controlling two-step bias operation; incorrect resets would skew switching cadence.
- Study notes: the `od_should_io_be_busy()` heuristic is architecture-specific policy baked into the governor default, not cpufreq core behavior.

## `sources/bpf-next/drivers/cpufreq/cpufreq_performance.c`
- Purpose: trivial governor that always drives policy to `policy->max`.
- Important symbols: `cpufreq_gov_performance_limits()`, `cpufreq_gov_performance`, optional `cpufreq_default_governor()`, optional `cpufreq_fallback_governor()`.
- Dependencies: cpufreq core, `__cpufreq_driver_target()`.
- Integration role: simple strict-target governor used directly or as fallback when dynamic switching is disallowed by a driver.
- Risks: minimal local complexity; behavior depends entirely on core limit handling and driver target implementation.
- Study notes: useful reference for the smallest valid governor implementation.

## `sources/bpf-next/drivers/cpufreq/cpufreq_powersave.c`
- Purpose: trivial governor that always drives policy to `policy->min`.
- Important symbols: `cpufreq_gov_powersave_limits()`, `cpufreq_gov_powersave`, optional `cpufreq_default_governor()`.
- Dependencies: cpufreq core, `__cpufreq_driver_target()`.
- Integration role: opposite of `performance`; provides a strict low-frequency policy governor.
- Risks: minimal. Any quirks come from driver min-frequency handling, not from this file.
- Study notes: compare with `performance` to see how setpolicy-style drivers can map governor names to fixed policies.

## `sources/bpf-next/drivers/cpufreq/cpufreq_stats.c`
- Purpose: per-policy statistics collection and sysfs reporting for transition count, time-in-state, reset, and transition matrix.
- Important symbols: `struct cpufreq_stats`, `cpufreq_stats_create_table()`, `cpufreq_stats_record_transition()`, `cpufreq_stats_free_table()`, sysfs attrs `total_trans`, `time_in_state`, `reset`, `trans_table`.
- Data model: allocates `time_in_state`, `freq_table`, and `trans_table` in one block; indexes frequencies by current policy freq table; records deltas using `local_clock()`.
- Dependencies: called by cpufreq core on policy bring-up/teardown and every post-transition.
- Integration role: optional observability layer attached to `policy->stats`, exposed under a `stats` sysfs group.
- Risks: reset is intentionally deferred via `reset_pending/reset_time` to avoid races with transition recording, using memory barriers. Transition tables can exceed `PAGE_SIZE`, in which case reporting is disabled with `-EFBIG`.
- Study notes: if stats seem inconsistent, first check whether current frequency exists in the policy freq table and whether reset is pending.

## `sources/bpf-next/drivers/cpufreq/cpufreq_userspace.c`
- Purpose: governor allowing userspace to set an explicit target frequency through `scaling_setspeed`.
- Important symbols: `struct userspace_policy`, `cpufreq_set()`, `show_speed()`, governor callbacks `*_init/start/stop/limits`.
- Control logic: `store_setspeed` captures the requested speed and calls `__cpufreq_driver_target()` under a governor-private mutex; `limits()` re-clamps the saved request against new min/max.
- Dependencies: cpufreq core sysfs/governor infrastructure and driver `target`/`target_index`.
- Integration role: stateful governor with per-policy `governor_data`; works only through explicit userspace writes instead of autonomous heuristics.
- Risks: `is_managed` protects against target requests outside active governor lifetime. Local locking must coexist with core `policy->rwsem`; the code assumes caller-side policy serialization for `governor_data` teardown.
- Study notes: this is the only governor here exposing `store_setspeed`/`show_setspeed`, which is why `cpufreq.c` checks those callbacks for `scaling_setspeed`.

## `sources/bpf-next/drivers/cpufreq/davinci-cpufreq.c`
- Purpose: SoC-specific cpufreq driver for TI DaVinci platforms using platform data and clocks.
- Important symbols: global `struct davinci_cpufreq cpufreq`, `davinci_target()`, `davinci_cpu_init()`, `davinci_driver`, platform probe/remove.
- Hardware path: target callback optionally raises voltage via platform data before increasing frequency, sets ARM clock rate, restores async clock, and lowers voltage after downscaling.
- Dependencies: platform data `struct davinci_cpufreq_config`, clock framework, generic cpufreq helpers (`cpufreq_generic_init`, `cpufreq_generic_get`, `cpufreq_generic_frequency_table_verify`).
- Integration role: classic `target_index` driver registered from a platform driver probe.
- Risks: uses global singleton state, CPU0-only policy, and legacy `platform_data`. Voltage changes are delegated to board code and not rolled back if later clock operations fail.
- Study notes: good example of a simple table-driven driver that relies on cpufreq core for policy/governor/sysfs behavior.

## `sources/bpf-next/drivers/cpufreq/e_powersaver.c`
- Purpose: x86 driver for VIA C7 Enhanced PowerSaver using MSR-based multiplier/voltage control.
- Important symbols: `struct eps_cpu_data`, module params `freq_failsafe_off`, `voltage_failsafe_off`, `set_max_voltage`, optional ACPI limit handling, `eps_set_state()`, `eps_target()`, `eps_cpu_init()`.
- Hardware path: reads current/max/min multiplier and voltage from MSRs, builds a freq table, and writes `MSR_IA32_PERF_CTL` for transitions after waiting for busy bits in `MSR_IA32_PERF_STATUS`.
- Dependencies: x86 MSR/TSC/cpu-id helpers, optional ACPI processor performance API, cpufreq generic frequency table verify.
- Integration role: standalone CPU-specific cpufreq driver with its own synthesized frequency table and module init/exit registration.
- Risks: hardware-facing and safety-sensitive. Busy-wait loops time out to `-ENODEV`; module params allow disabling sanity checks and overriding max voltage, which can weaken built-in safety assumptions.
- Study notes: most complexity is in `eps_cpu_init()`, which validates chip model/brand, enabled feature state, voltage/frequency sanity, optional ACPI BIOS limits, and then constructs the table.

## `sources/bpf-next/drivers/cpufreq/elanfreq.c`
- Purpose: cpufreq driver for AMD Elan using direct indexed I/O register programming.
- Important symbols: `elan_multiplier[]`, `elanfreq_table[]`, module param `max_freq`, `elanfreq_get_cpu_frequency()`, `elanfreq_target()`, `elanfreq_cpu_init()`.
- Hardware path: reads/writes chipset setup registers `REG_CSCIR`/`REG_CSCDR`, toggles hyperspeed mode, and uses a static frequency table whose entries may be invalidated above `max_freq`.
- Dependencies: x86 CPU identification, I/O port access, generic frequency-table verification.
- Integration role: no-auto-dynamic-switching driver using `target_index`; intended for a narrow legacy CPU family.
- Risks: mutates the static `elanfreq_table` in place during init, so it assumes a single applicable CPU/system context. Timing is enforced with fixed `udelay()` calls and IRQ disabling around port I/O.
- Study notes: frequencies must remain in ascending order because table validation and indexing depend on it.

## `sources/bpf-next/drivers/cpufreq/freq_table.c`
- Purpose: shared helpers for cpufreq frequency tables: min/max derivation, verification, target lookup, sysfs frequency listing, and sort detection.
- Important symbols: `cpufreq_frequency_table_cpuinfo()`, `cpufreq_frequency_table_verify()`, `cpufreq_generic_frequency_table_verify()`, `cpufreq_table_index_unsorted()`, `cpufreq_frequency_table_get_index()`, `cpufreq_table_validate_and_sort()`.
- Dependencies: cpufreq core helpers/macros and boost state (`cpufreq_boost_enabled()`, `policy->boost_enabled`).
- Integration role: used by many `target_index` drivers and by core initialization to validate and annotate `policy->freq_table`.
- Risks: boost frequencies are conditionally excluded from cpuinfo min/max depending on global/per-policy boost state. Unsorted tables are supported, but lookup semantics differ by relation and duplicate frequencies are rejected.
- Study notes: `cpufreq_table_validate_and_sort()` is the normal bring-up path: derive cpuinfo bounds, mark boost support, and classify sort order for later fast target selection.

## `sources/bpf-next/drivers/cpufreq/gx-suspmod.c`
- Purpose: cpufreq driver for Cyrix MediaGX / NatSemi Geode using suspend modulation rather than true PLL frequency switching.
- Important symbols: `struct gxfreq_params`, module params `pci_busclk`, `max_duration`, `stock_freq`, `gx_validate_speed()`, `gx_set_cpuspeed()`, `cpufreq_gx_verify()`, `cpufreq_gx_target()`.
- Hardware path: computes effective frequency from ON/OFF suspend modulation durations, programs chipset PCI config registers (`PCI_MODOFF`, `PCI_MODON`, `PCI_SUSCFG`, etc.), and wraps hardware changes in cpufreq transition begin/end notifications.
- Dependencies: PCI config access, Cyrix CPU helpers, cpufreq core transition APIs.
- Integration role: legacy no-auto-dynamic-switching driver without freq tables; it implements custom `verify`/`target`.
- Risks: frequency is approximate and derived from ratios. Driver uses global singleton state, CPU0-only assumptions, and direct chipset programming under local IRQ disable. `max_duration` materially changes minimum reachable effective frequency and latency.
- Study notes: this driver is useful for seeing a non-table cpufreq driver that still integrates correctly with transition notifications.

## `sources/bpf-next/drivers/cpufreq/highbank-cpufreq.c`
- Purpose: platform glue for Calxeda Highbank/ECX-2000 that coordinates voltage changes with `cpufreq-dt` via a clock notifier and IPC to ECME.
- Important symbols: `hb_voltage_change()`, `hb_cpufreq_clk_notify()`, `hb_cpufreq_clk_nb`, `hb_cpufreq_driver_init()`.
- Dependencies: device tree machine compatibility, PL320 IPC, clock notifier API, platform device instantiation of `"cpufreq-dt"`.
- Integration role: does not implement a cpufreq driver itself. Instead, it registers a PRE/POST clock-rate-change notifier so `cpufreq-dt` can safely adjust voltage via firmware before/after rate changes.
- Risks: retry loop is bounded by `HB_CPUFREQ_VOLT_RETRIES`; repeated IPC failure returns `NOTIFY_BAD`, which can veto clock changes. The file assumes CPU0 clock and DT bindings are present.
- Study notes: a good example of cpufreq integration via clk/firmware infrastructure rather than a custom `struct cpufreq_driver`.

## `sources/bpf-next/drivers/cpufreq/imx-cpufreq-dt.c`
- Purpose: i.MX-specific front-end that configures SoC constraints and then instantiates the generic `cpufreq-dt` driver.
- Important symbols: `imx7ulp_get_intermediate()`, `imx7ulp_target_intermediate()`, `imx7ulp_data`, `imx_cpufreq_dt_probe()`, `cpufreq_opp_token`.
- Dependencies: clocks, NVMEM fuses (`speed_grade`), OPP supported-hw filtering, device tree machine compatibility, `cpufreq-dt` platform data for intermediate clock switching on i.MX7ULP.
- Integration role: selects supported OPPs based on fuse-derived speed grade and market segment, or supplies intermediate-clock callbacks for i.MX7ULP, then registers a child `"cpufreq-dt"` platform device.
- Risks: fuse decoding is SoC-specific and branchy; wrong masks/shifts would hide or expose unsupported OPPs. The code assumes `cpu-supply` exists and only handles CPU0.
- Study notes: this file is mostly policy wiring around OPP tables, not frequency-switch hardware logic itself.

## `sources/bpf-next/drivers/cpufreq/imx6q-cpufreq.c`
- Purpose: full cpufreq driver for i.MX6Q-family SoCs with coordinated clock-parent switching and regulator/OPP management.
- Important symbols: bulk clocks `clks[]`, regulators `arm_reg`/`pu_reg`/`soc_reg`, `freq_table`, `imx6_soc_volt`, `imx6q_set_target()`, speed-grading helpers `imx6q_opp_check_speed_grading()` / `imx6ul_opp_check_speed_grading()`, `imx6q_cpufreq_driver`.
- Hardware path: finds target OPP voltage, raises PU/SOC/ARM rails before upscaling, temporarily re-parents clocks around PLL1 reprogramming, sets ARM clock divider/rate, then lowers voltages on downscale.
- Dependencies: clock framework, regulators, OPP framework, NVMEM or OCOTP regmap fuse reads, cpufreq generic table verify/get/init, EM registration, generic suspend helper.
- Integration role: SoC driver registered as a platform driver; uses OPP-generated frequency tables and advertises cooling-device plus energy-model support.
- Risks: transition sequence is delicate and SoC-family-specific, especially i.MX6UL/ULL special handling. Error recovery after clock-rate failure only restores ARM voltage, not the full prior clock tree state. Voltage arrays derived from DT property `fsl,soc-operating-points` can fall back to coarse defaults.
- Study notes: this is the richest hardware driver in the subset. Read probe first to understand OPP/fuse setup, then `imx6q_set_target()` for the actual transition choreography.
