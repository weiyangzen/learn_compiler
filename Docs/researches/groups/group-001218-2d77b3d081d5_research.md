## `sources/bpf-next/drivers/cpufreq/pmac64-cpufreq.c`
- Purpose: cpufreq driver for specific PowerMac G5 variants, with two operating points only (`CPUFREQ_HIGH`/`LOW`). Core state is global: `g5_cpu_freqs`, `g5_pmode_cur`, callback pointers `g5_switch_volt`, `g5_switch_freq`, `g5_query_freq`, and `transition_latency`.
- Mechanisms: supports SMU/SCOM-based switching on Neo2 (`g5_scom_switch_freq`, `g5_smu_switch_volt`, `g5_vdnap_switch_volt`) and platform-function/i2c switching on PowerMac7,2/7,3 (`g5_pfunc_switch_freq`, `g5_pfunc_switch_volt`). It discovers power-mode data and platform functions from OF/device-tree and PMF, then registers a standard `cpufreq_driver`.
- Risks/study notes: frequency and voltage ordering is hand-managed and platform-specific; several loops busy-wait on GPIO/platform-function completion and only warn on timeout. Global mutable state assumes a narrow hardware model and would be fragile under more dynamic CPU/device-tree behavior.

## `sources/bpf-next/drivers/cpufreq/powernow-k6.c`
- Purpose: legacy AMD K6 PowerNow! driver using I/O port + MSR programming. Key tables are `clock_ratio[]`, `index_to_register[]`, `register_to_index[]`, and `usual_frequency_table[]`; module parameters `max_multiplier` and `bus_frequency` override autodetection.
- Mechanisms: `powernow_k6_get_cpu_multiplier()` temporarily enables the PowerNow port via `MSR_K6_EPMR`, reads multiplier bits from `POWERNOW_IOPORT`, and maps them through register/index tables. `powernow_k6_set_cpu_multiplier()` disables cache, toggles the PowerNow port, and writes the requested ratio; policy setup derives available frequencies from `cpu_khz`, multiplier, and FSB.
- Risks/study notes: hardware access is extremely low-level and assumes single-CPU policy (`cpu 0` only). Frequency discovery depends on fuzzy matching against `usual_frequency_table`; unknown clocks require manual parameters, and wrong parameters can misprogram the processor.

## `sources/bpf-next/drivers/cpufreq/powernow-k7.c`
- Purpose: AMD K7 PowerNow! driver supporting legacy BIOS PSB/PST tables and optional ACPI perf states. Important globals: `powernow_table`, `fsb`, `latency`, `minimum_speed`, `maximum_speed`, `have_a0`, plus `acpi_force`.
- Mechanisms: startup checks CPUID PowerNow capabilities (`check_powernow()`), derives FSB from `cpu_khz`, then tries BIOS parsing (`powernow_decode_bios()`) or ACPI (`powernow_acpi_init()`). State transitions split FID and VID from `driver_data`, apply errata workarounds for A0 stepping, and write `MSR_K7_FID_VID_CTL`.
- Risks/study notes: BIOS scanning directly walks physical memory for `"AMDK7PNOW!"`; correctness depends on firmware tables matching live CPUID/FSB/maxfid/startvid. Half-multiplier invalidation and ACPI correction logic are tightly coupled to documented errata and are worth tracing alongside `powernow-k7.h`.

## `sources/bpf-next/drivers/cpufreq/powernow-k7.h`
- Purpose: hardware layout header for K7 FID/VID control and status MSRs. `union msr_fidvidctl` and `union msr_fidvidstatus` define the bitfields used by `powernow-k7.c`.
- Integration: the source file relies on symbolic access to `FID`, `VID`, `FIDC`, `VIDC`, `SGTC`, `CFID`, `MFID`, `SVID`, etc., instead of ad hoc masks/shifts. This makes the transition code readable and ties register semantics to the AMD-specific ABI.
- Risks/study notes: bitfield layout is compiler/endianness sensitive in principle, but here it is clearly intended for the target architecture and kernel build model. Review together with the MSR read/write paths to confirm which fields are live inputs versus debug/status.

## `sources/bpf-next/drivers/cpufreq/powernow-k8.c`
- Purpose: AMD Athlon64/Opteron cpufreq driver supporting both ACPI `_PSS` and deprecated PSB/PST firmware tables. Central per-policy state lives in `struct powernow_k8_data`, exposed through per-CPU `powernow_data`.
- Mechanisms: transition logic is explicit 3-phase FID/VID sequencing: `core_voltage_pre_transition()`, `core_frequency_transition()`, `core_voltage_post_transition()`, all built on `write_new_fid()`, `write_new_vid()`, and status polling of `MSR_FIDVID_STATUS`. Init prefers ACPI (`powernow_k8_cpu_init_acpi()`), falls back to BIOS PSB scanning (`find_psb_table()`), and serializes transitions with `fidvid_mutex`.
- Risks/study notes: correctness depends on BIOS/ACPI tables matching hardware voltage/frequency constraints; the code contains extensive sanity checks but still directly manipulates MSRs. The split between per-core policy data, core topology sharing, and ACPI-vs-PSB behavior is the main structure to study.

## `sources/bpf-next/drivers/cpufreq/powernow-k8.h`
- Purpose: shared definitions for K8 PowerNow state, register constants, PST/PSB structures, and ACPI control-field masks. `struct powernow_k8_data` is the main runtime contract between init/target/get paths in `powernow-k8.c`.
- Important symbols: MSR constants (`MSR_FIDVID_CTL`, `MSR_FIDVID_STATUS`), FID/VID validity masks, low/high FID table boundaries, transition timing units (`STOP_GRANT_5NS`, `PLL_LOCK_CONVERSION`, `VST_UNITS_20US`), and `_PSS` bitfield masks/shifts.
- Study notes: this header encodes most of the hardware model and transition constraints; understanding it first makes the phase-based transition code in `powernow-k8.c` much easier to follow.

## `sources/bpf-next/drivers/cpufreq/powernv-cpufreq.c`
- Purpose: cpufreq driver for bare-metal IBM POWER (OPAL/powernv), using firmware-advertised Pstates rather than direct PLL programming. Main global structures are `powernv_freqs[]`, `powernv_pstate_info`, per-chip throttling state, and per-policy `global_pstate_info` for POWER8 ramp-down behavior.
- Mechanisms: `init_powernv_pstates()` reads `/ibm,opal/power-mgt` properties, builds a frequency table plus reverse map from pstate id to table index, and tags boost entries. Runtime uses POWER SPRs (`PMCR`, `PMSR`) via `set_pstate()`/`powernv_read_cpu_freq()`, handles OCC/thermal throttling with workqueues and notifiers, and on POWER8 independently ramps global pstate down over time with a timer and quadratic decay.
- Risks/study notes: the code mixes cpufreq policy handling, firmware topology, throttling telemetry, reboot coordination, and POWER8-specific global/local pstate semantics. Study `pstate_to_idx()`/`idx_to_pstate()`, OCC notifier flow, and gpstate timer interactions first.

## `sources/bpf-next/drivers/cpufreq/powernv-trace.h`
- Purpose: tracepoint definition header for `powernv_throttle` events under trace system `power`.
- Important symbols: `TRACE_EVENT(powernv_throttle, ...)` records chip id, reason string, and pmax; the header also sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` for trace generation.
- Integration/study notes: `powernv-cpufreq.c` emits this trace on throttle state changes, so this file is the ABI for ftrace/perf consumers observing firmware-enforced power throttling.

## `sources/bpf-next/drivers/cpufreq/pxa2xx-cpufreq.c`
- Purpose: cpufreq driver for Intel/Marvell PXA25x/PXA27x, with static frequency/voltage tables and optional regulator support. Key tables are `pxa255_run_freqs`, `pxa255_turbo_freqs`, and `pxa27x_freqs`; module params `pxa255_turbo_table` and `pxa27x_maxfreq` shape policy.
- Mechanisms: `find_freq_tables()` selects the active table by CPU type and turbo mode, `pxa_set_target()` adjusts `vcc_core` before/after `clk_set_rate()` depending on direction, and init synthesizes cpufreq tables from the static arrays before registering a standard driver with `driver_data = &pxa_cpufreq_data`.
- Risks/study notes: frequency/voltage coordination is best-effort; the code explicitly suppresses errors on voltage reduction after a successful clock change. Table generation is simple, but policy correctness depends on accurate CPU-type detection and `pxa27x_maxfreq` tuning.

## `sources/bpf-next/drivers/cpufreq/pxa3xx-cpufreq.c`
- Purpose: cpufreq driver for PXA3xx SoCs, encoding clock tree settings per operating point in `struct pxa3xx_freq_info`. The `OP(...)` macro populates CPU/bus/memory dividers and nominal voltages for PXA300/PXA320 tables.
- Mechanisms: `setup_freqs_table()` converts those arrays into a cpufreq table; `pxa3xx_cpufreq_set()` applies the selected profile by updating ACCR-related clock fields via `pxa3xx_clk_update_accr()`, first core frequency then bus frequency, with interrupts disabled.
- Risks/study notes: this file stores voltage numbers (`vcc_core`, `vcc_sram`) but never programs regulators, so they are descriptive only in the visible code. The interesting part is the mapping between cpufreq entries and ACCR register fields.

## `sources/bpf-next/drivers/cpufreq/qcom-cpufreq-hw.c`
- Purpose: Qualcomm hardware-managed cpufreq driver for LUT-based frequency domains (`qcom,cpufreq-hw` / `qcom,cpufreq-epss`). `struct qcom_cpufreq_soc_data` abstracts register layout differences; each domain uses `struct qcom_cpufreq_data`.
- Mechanisms: probe maps up to `MAX_FREQ_DOMAINS` MMIO regions, exposes a clock per domain, and registers a cpufreq driver. Per-policy init reads the hardware LUT (`qcom_cpufreq_hw_read_lut()`), dynamically builds OPPs/freq table, programs `reg_perf_state` on target/fast-switch, and optionally tracks LMh throttling via IRQ + delayed work, reporting thermal pressure with `arch_update_hw_pressure()`.
- Risks/study notes: `qcom_cpufreq_hw_cpu_exit()` frees both `policy->freq_table` and `data`; `data` points into the global `qcom_cpufreq.data` array allocated in probe, so this is a visible lifetime hazard, especially for shared domains. Also note the split between normal performance-state reads and throttled-frequency reads.

## `sources/bpf-next/drivers/cpufreq/qcom-cpufreq-nvmem.c`
- Purpose: Qualcomm helper driver that selects SoC/speedbin-specific OPP subsets before instantiating `cpufreq-dt`. It does not implement frequency switching itself; it configures OPP filtering from nvmem/SMEM and optional power-domain attachments.
- Mechanisms: SoC-specific `qcom_cpufreq_match_data` supplies a `get_version()` callback to derive `drv->versions` and sometimes a property name like `"speedX-pvsY-vZ"`. Probe applies `dev_pm_opp_set_config()` per CPU with `supported_hw` and `prop_name`, optionally attaches required PM domains, then registers a `"cpufreq-dt"` platform device.
- Risks/study notes: correctness hinges on efuse/SMEM decoding helpers (`get_krait_bin_format_a/b`, various `*_name_version()` functions). Cleanup is centralized and important because the driver maintains per-CPU OPP config tokens and attached domain lists.

## `sources/bpf-next/drivers/cpufreq/qoriq-cpufreq.c`
- Purpose: Freescale/NXP QorIQ cpufreq driver that changes CPU rate by switching the CPU clock’s parent among preconfigured parent clocks. Per-policy state is `struct cpu_data` with parent clock array and generated freq table.
- Mechanisms: init inspects the CPU clock’s parents, builds a table from each parent’s rate, removes duplicates (`freq_table_redup()`), sorts descending (`freq_table_sort()`), derives related CPUs sharing the same clock (`set_affected_cpus()`), and estimates transition latency from bus frequency. Target simply sets `policy->clk`’s parent to the selected parent clock.
- Risks/study notes: behavior depends heavily on the clock tree exposing useful alternate parents; there is no voltage handling. The blacklist against specific clockgen compatibles is an important integration constraint tied to erratum A-008083.

## `sources/bpf-next/drivers/cpufreq/raspberrypi-cpufreq.c`
- Purpose: thin helper driver for Raspberry Pi that queries firmware-backed clock min/max at runtime, creates dynamic OPPs at fixed 100 MHz spacing, then spawns `cpufreq-dt`.
- Mechanisms: probe gets CPU0’s clock, rounds minimum and maximum available rates, adds one OPP per `RASPBERRYPI_FREQ_INTERVAL`, and registers a `"cpufreq-dt"` platform device. Remove tears down dynamic OPPs and unregisters that device.
- Risks/study notes: the visible model assumes evenly spaced firmware-supported frequencies between the rounded endpoints. This file is mostly glue; real policy logic is delegated to `cpufreq-dt`.

## `sources/bpf-next/drivers/cpufreq/rcpufreq_dt.rs`
- Purpose: Rust implementation of the generic `cpufreq-dt` driver, mirroring the usual OPP-based cpufreq flow in safe abstractions. `CPUFreqDTDevice` owns the OPP table, frequency table, cpumask, optional OPP config token, and clock handle.
- Mechanisms: `init()` gets the CPU device, optionally configures regulator supply names from DT, resolves OPP-sharing CPUs, creates/loads the OPP table, sets policy latency/suspend frequency/dvfs flags, installs the OPP-generated freq table, and binds the clock. `target_index()` calls `opp_table.set_rate(freq)`, `get()` uses `policy.generic_get()`, and `register_em()` delegates to OPP EM registration.
- Risks/study notes: the code explicitly uses `unsafe` only when handing Rust-owned freq/clk objects to C-facing cpufreq policy state. The interesting study point is how it maps the classic C cpufreq-dt lifecycle onto Rust traits (`cpufreq::Driver`, `opp::ConfigOps`, `platform::Driver`).

## `sources/bpf-next/drivers/cpufreq/s3c64xx-cpufreq.c`
- Purpose: Samsung S3C64xx cpufreq driver with optional VDDARM regulator support. The frequency table maps entries to DVFS voltage buckets through `driver_data`, and `s3c64xx_dvfs_table[]` supplies voltage ranges when regulators are enabled.
- Mechanisms: init gets `armclk`, optionally acquires `vddarm`, filters table entries unsupported by the regulator or `clk_round_rate()`, and uses `cpufreq_generic_init()`. `s3c64xx_cpufreq_set_target()` raises voltage before frequency increases and lowers it after frequency decreases, attempting clock rollback if the post-decrease voltage write fails.
- Risks/study notes: all policy is single-CPU (`cpu 0` only) and table validity is mutated in place at init. Study the regulator filtering path first, because it determines which frequencies remain visible to cpufreq.

## `sources/bpf-next/drivers/cpufreq/s5pv210-cpufreq.c`
- Purpose: Samsung S5PV210 cpufreq driver that directly programs clock-controller and DMC registers, while coordinating ARM/INT regulators and DRAM refresh timing. Performance levels are `L0`..`L4`; tables include `s5pv210_freq_table`, `dvs_conf[]`, and `clkdiv_val[][]`.
- Mechanisms: probe maps clock/DMC MMIO from DT and gets `vddarm`/`vddint`. `s5pv210_target()` is a large transition routine that may reprogram dividers, switch temporarily between APLL and MPLL, adjust MFC/G3D muxes, and recompute DRAM refresh values via `s5pv210_set_refresh()`, with voltage ordered around frequency direction.
- Risks/study notes: this is hardware-sequencing-heavy code with many ordered MMIO polls and a reboot-time forced drop to `SLEEP_FREQ`. The `no_cpufreq_access` guard and direct register hacking show why the comment calls it a temporary workaround before migration to `cpufreq-dt`.

## `sources/bpf-next/drivers/cpufreq/sa1110-cpufreq.c`
- Purpose: SA1110 cpufreq driver tightly coupled to SDRAM timing reprogramming. It models SDRAM devices with `struct sdram_params`, derives controller settings into `struct sdram_info`, and uses the preexisting `sa11x0_freq_table`.
- Mechanisms: `sdram_calculate_timing()` computes `MDCNFG`, `MDREFR`, and `MDCAS[]` from the chosen SDRAM part and target CPU clock; `sa1110_target()` temporarily forces rapid refresh, then uses inline assembly in a cacheline-aligned sequence to rewrite memory-controller registers and `PPCR` while interrupts are disabled, finally restoring normal refresh.
- Risks/study notes: this is one of the most hardware-sensitive drivers here; wrong SDRAM parameters can corrupt memory. The driver supports board-specific default SDRAM names and otherwise relies on the `sdram=` module parameter.

## `sources/bpf-next/drivers/cpufreq/sc520_freq.c`
- Purpose: minimal cpufreq driver for AMD Elan sc520, exposing only 100 MHz and 133 MHz via a tiny static table.
- Mechanisms: init checks x86 vendor/family/model and ioremaps the MMCR CPUCTL register. `sc520_freq_get_cpu_frequency()` decodes the low two bits of CPUCTL; `sc520_freq_target()` updates those bits with interrupts disabled.
- Risks/study notes: there is no voltage handling, topology logic, or dynamic discovery. The code assumes the default MMCR base and direct register semantics; unexpected CPUCTL values are only logged.

## `sources/bpf-next/drivers/cpufreq/scmi-cpufreq.c`
- Purpose: cpufreq driver over ARM SCMI performance protocol, using firmware-provided OPPs and asynchronous frequency commands. Per-policy state is `struct scmi_data` with domain id, OPP count, shared-CPU mask, and a frequency QoS request for SCMI-imposed max limits.
- Mechanisms: init resolves the SCMI perf domain from CPU DT (`clocks` or `"perf"` power-domain), finds CPUs sharing that domain, adds dynamic OPPs with `perf_ops->device_opps_add()`, initializes a cpufreq table from OPP, enables fast-switch if firmware supports it, and registers for `SCMI_EVENT_PERFORMANCE_LIMITS_CHANGED` to update `policy->constraints`. Runtime uses `perf_ops->freq_set()`/`freq_get()`.
- Risks/study notes: several behaviors are firmware-driven and can differ per platform: transition latency, rate limiting, fast switch, power scale, and event notifications. The interaction between SCMI sharing masks and OPP sharing masks is the key integration detail.

## `sources/bpf-next/drivers/cpufreq/scpi-cpufreq.c`
- Purpose: older ARM SCPI-based cpufreq driver, conceptually similar to the SCMI one but using the `scpi_ops` API and a simpler per-policy `struct scpi_data`.
- Mechanisms: init asks firmware to add OPPs to the CPU device, derives the shared cpumask from `device_domain_id()`, marks OPPs shared, builds a cpufreq table from OPP, and gets the CPU clock for `get`/`target_index` via `clk_get_rate()` and `clk_set_rate()`. Driver registration is done from a platform driver once `get_scpi_ops()` succeeds.
- Risks/study notes: unlike SCMI, fast switching is explicitly disabled and there is no event-based limit handling. The file is mostly glue between SCPI firmware services, OPP core, and the generic cpufreq framework.

## `sources/bpf-next/drivers/cpufreq/sh-cpufreq.c`
- Purpose: generic SuperH cpufreq driver layered directly on the SH clock framework, with per-CPU `struct clk` storage and optional frequency-table use when the clock exposes one.
- Mechanisms: `sh_cpufreq_target()` marshals target frequency to the policy CPU via `work_on_cpu()`, rounds the rate with `clk_round_rate()`, and wraps `clk_set_rate()` with cpufreq transition begin/end notifications. Verify falls back to rounded-rate min/max if no frequency table exists.
- Risks/study notes: `sh_cpufreq_cpu_init()` assigns the result of `clk_get(dev, "cpu_clk")` to a local `cpuclk` pointer, but visible code never stores it back into `per_cpu(sh_cpuclk, cpu)`, while other paths read from `per_cpu(sh_cpuclk, cpu)`; that looks like a lifetime/state bug worth checking first.

## `sources/bpf-next/drivers/cpufreq/sparc-us2e-cpufreq.c`
- Purpose: UltraSPARC-IIe cpufreq driver that changes ESTAR divisors and retunes memory refresh/self-refresh around those changes. Each CPU gets a tiny per-CPU frequency table in `us2e_freq_table`.
- Mechanisms: low-level helpers read/write Hummingbird registers via ASI physical-bypass access; `us2e_transition()` sequences divider changes with memory self-refresh and refresh-counter adjustments computed by `frob_mem_refresh()`. `us2e_freq_get()` and `us2e_freq_target()` execute on the target CPU with SMP callbacks.
- Risks/study notes: `us2e_freq_cpu_init()` visibly writes multiple entries into `table[2]` and then places `CPUFREQ_TABLE_END` at `table[3]`, which looks like an indexing bug that would corrupt the frequency table. The memory-refresh sequencing is also hardware-critical and should be reviewed alongside the UltraSPARC-IIe ESTAR rules.

## `sources/bpf-next/drivers/cpufreq/sparc-us3-cpufreq.c`
- Purpose: UltraSPARC-III cpufreq driver using Safari config register divisors 1, 2, and 32. Like the IIe driver, it builds a small per-CPU cpufreq table at init.
- Mechanisms: reads and writes the Safari config register with ASI accesses on the target CPU, maps divisor bits to effective clock via `get_current_freq()`, and uses `smp_call_function_single()` for both reads and updates.
- Risks/study notes: this driver is much simpler than the US-IIe version because it only flips divider bits and has no SDRAM retiming logic. Main study point is the tight mapping between `SAFARI_CFG_DIV_*` bits and the cpufreq table entries.

## `sources/bpf-next/drivers/cpufreq/spear-cpufreq.c`
- Purpose: ST SPEAr cpufreq driver using DT-provided `cpufreq_tbl` values and the clock framework. Global state stores the CPU clock, transition latency, and generated frequency table.
- Mechanisms: probe reads `clock-latency` and `cpufreq_tbl` from CPU0’s OF node, allocates a cpufreq table, gets `cpu_clk`, and registers the driver. Normal targets call `clk_set_rate()` directly, but SPEAr1340 is special: it chooses a source clock (`sys_syn_clk`, `pll1_clk`, `pll2_clk`, `pll3_clk`) via `spear1340_cpu_get_possible_parent()` and then retargets the sys clock parent in `spear1340_set_cpu_rate()`.
- Risks/study notes: the SPEAr1340 path hardcodes source-selection ranges and assumes source clocks run at 2x intended CPU rate. This file is mostly clock-tree orchestration; there is no visible voltage or thermal coordination.
