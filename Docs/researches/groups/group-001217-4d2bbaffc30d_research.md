## `sources/bpf-next/drivers/cpufreq/intel_pstate.c`
- Purpose: Intel-native cpufreq driver implementing both `intel_pstate` active mode and `intel_cpufreq` passive mode, covering legacy PERF_CTL control and newer HWP/HWP-EPP flows.
- Important symbols: `struct cpudata` is the core per-CPU state carrier; `struct pstate_funcs` abstracts model-specific MSR/P-state logic; `global` holds sysfs-tunable global limits; `intel_pstate` and `intel_cpufreq` are the two registered `cpufreq_driver` instances.
- Key logic: active mode samples `APERF/MPERF/TSC` (`intel_pstate_sample()`, `get_target_pstate()`, `intel_pstate_adjust_pstate()`); HWP mode programs `MSR_HWP_REQUEST` with min/max/desired/EPP; passive mode maps target frequencies to pstate/HWP levels (`intel_cpufreq_update_pstate()`).
- Dependencies/configuration: heavy x86 MSR use, cpufreq core, scheduler update-util hooks, ACPI `_PSS/_PPC` and CPPC when enabled, hybrid-capacity and energy-model support under `CONFIG_ENERGY_MODEL`, HWP-notify interrupts, thermal interrupt headers.
- Integration role: central Intel scaling policy driver; also exports sysfs controls such as `status`, `no_turbo`, `min_perf_pct`, `max_perf_pct`, `hwp_dynamic_boost`, and HWP EPP preference attributes.
- Risks: high concurrency complexity around cached HWP request/capability MSRs, update-util callbacks, hotplug/suspend, and hybrid capacity updates; many behavior branches depend on firmware state, CPU feature bits, and ACPI data quality.
- Study notes: follow init flow from `intel_pstate_init()` to driver registration, then compare active-mode `intel_pstate_set_policy()` against passive-mode `intel_cpufreq_target()/fast_switch()/adjust_perf()`. Hybrid-specific code is concentrated around HWP scaling adjustment and scheduler capacity registration.

## `sources/bpf-next/drivers/cpufreq/kirkwood-cpufreq.c`
- Purpose: very small cpufreq driver for Marvell Kirkwood that switches the CPU clock parent between `cpu_clk` and `ddr_clk`.
- Important symbols: global `priv` holds clocks, MMIO base, and device; `kirkwood_freq_table[]` has exactly two runtime-populated states; `CPU_SW_INT_BLK` blocks CPU interrupts during transition.
- Key logic: `kirkwood_cpufreq_target()` disables local IRQs, masks CPU switch interrupts in MMIO, re-parents `powersave_clk`, enters `cpu_do_idle()` while hardware performs the switch, then restores interrupt delivery.
- Dependencies/configuration: OF CPU node clock names `"cpu_clk"`, `"ddrclk"`, `"powersave"`; one platform MMIO resource; cpufreq generic frequency-table helpers.
- Integration role: platform driver probes hardware resources/clocks, fills the frequency table from actual clock rates, then registers the cpufreq driver.
- Risks: global singleton state assumes one instance/system-wide control; clock parent changes are not checked for errors; transition sequencing relies on hardware behavior during `cpu_do_idle()`.
- Study notes: the entire policy surface is effectively two frequencies. Review probe-time clock acquisition and cleanup paths before looking at the target callback.

## `sources/bpf-next/drivers/cpufreq/longhaul.c`
- Purpose: cpufreq driver for older VIA C3/Cyrix parts using Longhaul/Powersaver MSRs, including optional software-driven voltage scaling.
- Important symbols: CPU/version constants (`TYPE_LONGHAUL_V1/V2`, `TYPE_POWERSAVER`), `mults[]`/`eblcr[]` mapping tables, `longhaul_table`, `longhaul_flags`, and module params `enable`, `scale_voltage`, `disable_acpi_c3`, `revid_errata`.
- Key logic: `longhaul_cpu_init()` identifies CPU model/stepping and selects multiplier tables; `longhaul_get_ranges()` derives valid frequency states; `longhaul_setstate()` performs the dangerous transition sequence with IRQ masking, PIC masking, PCI/ACPI arbitration control, and Longhaul MSR writes.
- Dependencies/configuration: x86 MSRs from `longhaul.h`, ACPI processor/C3 support, PCI northbridge/southbridge quirks, raw port I/O, single-CPU-only operation.
- Integration role: legacy hardware-specific cpufreq backend registered only when explicitly enabled; exit path restores max multiplier before unregistering.
- Risks: code explicitly warns it may be dangerous; lots of board/stepping heuristics, guessed FSB values, retry fallbacks, and low-level bus-master/arbitration manipulation. SMP and APIC configurations are rejected.
- Study notes: start with `longhaul_init()` gating conditions, then trace `longhaul_cpu_init()` and `longhaul_setstate()`. Voltage scaling is layered on top through encoded VID bits in `driver_data`.

## `sources/bpf-next/drivers/cpufreq/longhaul.h`
- Purpose: hardware definition header for the VIA Longhaul driver, containing MSR layouts plus multiplier and voltage lookup tables.
- Important symbols: `union msr_bcr2`, `union msr_longhaul`; multiplier decode/encode arrays for Samuel/Ezra/Ezra-T/Nehemiah families; `struct mV_pos` plus VRM 8.5/mobile VRM conversion tables.
- Dependencies/configuration: consumed entirely by `longhaul.c`; encodes CPU-family-specific ratio semantics and VID mappings that the driver uses to build cpufreq tables and voltage steps.
- Integration role: ABI-like source of truth for bitfields and table-driven translation between MSR encodings, human multipliers, and voltage positions.
- Risks: bitfield layout correctness is architecture/compiler-sensitive; many table entries use `-1` sentinels and reserved encodings, so callers must validate indexes carefully.
- Study notes: understand `mults[]` as “write encoding -> ratio” and `eblcr[]` as “read encoding -> ratio”; voltage tables map logical VID positions to millivolt values and back.

## `sources/bpf-next/drivers/cpufreq/longrun.c`
- Purpose: cpufreq driver for Transmeta LongRun-capable CPUs, programming policy as percentage bounds rather than direct frequency steps.
- Important symbols: `longrun_low_freq`/`longrun_high_freq`, `longrun_get_policy()`, `longrun_set_policy()`, `longrun_determine_freqs()`, and `longrun_driver`.
- Key logic: reads/writes `MSR_TMTA_LONGRUN_FLAGS` and `MSR_TMTA_LONGRUN_CTRL`; converts min/max kHz to percent bounds; discovers low/high frequency either through the LRTI interface or by probing current performance percentage and solving the linear relation.
- Dependencies/configuration: Transmeta-specific CPUID leaves and MSRs, cpufreq setpolicy flow rather than target-index tables.
- Integration role: exposes a standard cpufreq policy interface backed by LongRun firmware/microcode abstractions.
- Risks: percentage/frequency conversion assumes the documented linear model; fallback discovery path depends on transient control writes and heuristics when LRTI is absent.
- Study notes: this driver is structurally simpler than most table-based ones; the nontrivial part is `longrun_determine_freqs()`.

## `sources/bpf-next/drivers/cpufreq/loongson2_cpufreq.c`
- Purpose: cpufreq driver for Loongson-2 processors using a clock-modulation table and an optional Loongson-specific wait routine.
- Important symbols: `nowait` module param, `loongson2_cpufreq_notifier_block`, `loongson2_cpu_wait()`, and external `loongson2_clockmod_table`/`loongson2_cpu_set_rate()`.
- Key logic: `loongson2_cpufreq_cpu_init()` populates runtime frequencies from `cpu_clock_freq`; `loongson2_cpufreq_target()` converts table `driver_data` fractions into a target kHz and calls `loongson2_cpu_set_rate()`.
- Dependencies/configuration: arch Loongson headers provide `cpu_clock_freq`, `LOONGSON_CHIPCFG`, frequency table, and rate-setting routine; notifier updates `udelay_val` after transitions.
- Integration role: registers a platform driver ID plus the cpufreq driver, and optionally replaces the architecture `cpu_wait` callback to use a chipset-specific wait mode.
- Risks: visible code depends on external table/state definitions not shown here; wait-path replacement is global and timing-sensitive; comments note 2E revisions do not support the feature.
- Study notes: most platform-specific logic is external. In this file, focus on init/registration and the custom wait implementation.

## `sources/bpf-next/drivers/cpufreq/loongson3_cpufreq.c`
- Purpose: Loongson-3 cpufreq driver using a mailbox/SMC-like firmware service interface to query and set DVFS levels.
- Important symbols: `union smc_message`, `do_service_request()`, per-CPU `struct loongson3_freq_data`, `cpufreq_mutex[MAX_PACKAGES]`, and firmware command/feature IDs.
- Key logic: `do_service_request()` serializes per-package access to IOCSR mailbox registers, triggers a soft interrupt, polls for completion, and returns firmware-provided values. `configure_freq_table()` builds per-CPU tables from firmware levels and boost thresholds.
- Dependencies/configuration: LoongArch IOCSR registers, package/core topology from `cpu_data[]`, cpufreq boost support, platform device `"loongson3_cpufreq"`.
- Integration role: probe enables DVFS/boost firmware features, registers the cpufreq driver, and shares one discovered frequency table across sibling CPUs in a policy.
- Risks: mailbox protocol failures collapse to `-EPERM`; polling loop has fixed retry budget; per-CPU/shared-table lifetime is tied to `devm` allocation on the platform device.
- Study notes: the firmware protocol is the main subject here. Trace probe -> feature enable -> table discovery -> target-setting by firmware level index.

## `sources/bpf-next/drivers/cpufreq/mediatek-cpufreq-hw.c`
- Purpose: MediaTek cpufreq driver for hardware-managed DVFS domains, with optional hybrid FDVFS control on newer variants.
- Important symbols: `struct mtk_cpufreq_domain`, `struct mtk_cpufreq_variant`, register index enum and offsets, `mtk_cpu_create_freq_table()`, `mtk_cpufreq_hw_target_index()`, and `mtk_cpufreq_hw_fast_switch()`.
- Key logic: per-policy init maps the performance-domain MMIO region, enables hardware, polls readiness bits, and builds a frequency table from the LUT. Frequency changes either write a perf-state index or, for hybrid FDVFS variants, program a separate FDVFS MMIO area per CPU.
- Dependencies/configuration: DT compatible selects base vs `mt8196` variant; performance-domain phandles determine shared cpumasks and resource index; EM power values come from hardware power table registers.
- Integration role: cpufreq backend for hardware DVFS blocks, with `register_em` support and fast switching enabled.
- Risks: resource handling mixes manual `request_mem_region()/ioremap()` with devm allocations; fast-switch path assumes LUT/index mapping stays stable; hybrid FDVFS frequency writes bypass index programming.
- Study notes: compare variant init and resource indexing first, especially the `is_hybrid_dvfs` offset adjustment. The EM callback uses register-resident power numbers rather than OPP data.

## `sources/bpf-next/drivers/cpufreq/mediatek-cpufreq.c`
- Purpose: software DVFS driver for MediaTek CPU clusters, coordinating clocks, regulators, OPP tables, and optional CCI dependency.
- Important symbols: `struct mtk_cpu_dvfs_info`, `mtk_cpufreq_voltage_tracking()`, `mtk_cpufreq_set_target()`, `mtk_cpufreq_opp_notifier()`, and per-SoC `mtk_cpufreq_platform_data`.
- Key logic: target changes may raise voltage first, temporarily reparent CPU clock to an intermediate clock, retune the PLL, switch back, then lower voltage. If both `proc` and `sram` rails exist, software enforces `Vsram - Vproc` spacing constraints.
- Dependencies/configuration: clocks `"cpu"` and `"intermediate"`, optional regulators `"proc"`/`"sram"`, OPP tables from DT, optional `mediatek,cci` phandle and device-link readiness, machine-compatible table used to spawn a synthetic platform device.
- Integration role: standard cpufreq/OPP-backed DVFS driver with cooling-device and energy-model support, one `mtk_cpu_dvfs_info` per OPP-sharing CPU cluster.
- Risks: complex rollback/error handling around voltage and clock transitions; global list of DVFS domains; OPP notifier may trigger policy retargeting while regulator state is mutable.
- Study notes: the heart is `mtk_cpufreq_set_target()`. Read it together with `mtk_cpufreq_voltage_tracking()` and the OPP notifier to understand steady-state vs reactive voltage changes.

## `sources/bpf-next/drivers/cpufreq/mvebu-cpufreq.c`
- Purpose: minimal Armada XP/370 cpufreq bootstrap that registers OPPs and then instantiates generic `cpufreq-dt`.
- Important symbols: single init function `armada_xp_pmsu_cpufreq_init()`.
- Key logic: only on `marvell,armadaxp`, verifies a newer CPU clock DT binding by checking register resource presence, then for each CPU adds two OPPs at full and half clock rate and marks them shared, finally registers a `cpufreq-dt` platform device.
- Dependencies/configuration: DT compatible nodes `marvell,armadaxp` and `marvell,armada-xp-cpu-clock`, CPU clocks, OPP core.
- Integration role: compatibility shim that converts legacy Armada platforms into something `cpufreq-dt` can consume.
- Risks: only two fixed OPPs are exposed; probe exits quietly on old DTs; errors during per-CPU OPP registration abort init with partial work already done.
- Study notes: this file does not implement scaling itself; it prepares data for the generic driver.

## `sources/bpf-next/drivers/cpufreq/p4-clockmod.c`
- Purpose: cpufreq driver using Pentium 4/Xeon thermal clock modulation MSRs to approximate lower effective frequencies by duty-cycle throttling.
- Important symbols: duty-cycle enum (`DC_*`), `cpufreq_p4_setdc()`, `p4clockmod_table[]`, `has_N44_O17_errata[]`, and `stock_freq`.
- Key logic: target transitions write `MSR_IA32_THERM_CONTROL` on each sibling CPU in the policy; `cpufreq_p4_get()` infers effective frequency from the programmed duty cycle; init builds a table as fractions of `stock_freq`.
- Dependencies/configuration: Intel ACC/ACPI feature checks, speedstep helper library for nominal frequency discovery, SMT sibling masks.
- Integration role: legacy fallback driver; explicitly not auto-loadable via module table because better EST/acpi-cpufreq drivers are preferred where available.
- Risks: this is throttling, not real voltage/frequency scaling; errata force disabling low duty cycles on some CPUs; one global `stock_freq` is shared across policies.
- Study notes: read the warnings in `cpufreq_p4_get_frequency()` and the errata handling in `cpufreq_p4_cpu_init()` to understand why the driver is discouraged.

## `sources/bpf-next/drivers/cpufreq/pasemi-cpufreq.c`
- Purpose: cpufreq driver for PA Semi PWRficient using astate transitions through SDC/Gizmo MMIO blocks.
- Important symbols: `pas_freqs[]` mapping five astates, `get_astate_freq()`, `set_astate()`, `current_astate`, and the two mapped bases `sdcpwr_mapbase`/`sdcasr_mapbase`.
- Key logic: init maps SDC/Gizmo resources from OF, reads frequency per astate from hardware, determines current astate, and exposes a frequency table; target writes the selected astate to all online CPUs and updates `ppc_proc_freq`.
- Dependencies/configuration: OF compatibles for PA6T/`pasemi,pwrficient`, PowerPC globals like `ppc_proc_freq`, per-CPU astate registers.
- Integration role: platform-specific cpufreq provider for PA Semi systems with shared astate control.
- Risks: global MMIO mappings and global `current_astate`; target updates all online CPUs rather than only one policy CPU; cleanup intentionally avoids unmapping after system is running.
- Study notes: this file is straightforward. The main hardware abstraction is “astate index -> frequency” with system-wide updates.

## `sources/bpf-next/drivers/cpufreq/pcc-cpufreq.c`
- Purpose: ACPI PCC (Processor Clocking Control) firmware cpufreq driver using a shared-memory command channel plus a doorbell register.
- Important symbols: `struct pcc_header`, per-CPU `struct pcc_cpu` offsets, `pcc_cmd()`, `pcc_get_freq()`, `pcc_cpufreq_target()`, and ACPI evaluators `pcc_cpufreq_evaluate()` / `pcc_get_offset()`.
- Key logic: ACPI `PCCH` provides shared-memory and doorbell resources, `PCCP` provides per-CPU input/output offsets. Commands write request buffers, ring the doorbell, poll for `CMD_COMPLETE`, then read status/output fields.
- Dependencies/configuration: ACPI namespace methods `PCCH`, `PCCP`, optional `_OSC`; shared memory mapped with `ioremap`; global spinlock serializes firmware channel access.
- Integration role: firmware-mediated cpufreq driver when BIOS exposes PCC instead of native scaling interfaces; disables auto dynamic switching on systems with more than 4 CPUs.
- Risks: single global command channel is a bottleneck; polling-based completion and fixed loop count may fail on slow firmware; frequency calculations are percent-of-nominal and depend on firmware correctness.
- Study notes: focus on the ACPI contract first. The driver logic is simple once the shared-memory format and per-CPU offsets are understood.

## `sources/bpf-next/drivers/cpufreq/pmac32-cpufreq.c`
- Purpose: PowerMac 32-bit cpufreq driver supporting several Apple laptop/desktop mechanisms: PMU-controlled switching, GPIO slewing, 7447A DFS, and 750FX PLL control.
- Important symbols: `low_freq`/`hi_freq`/`cur_freq`, function pointers `set_speed_proc` and `get_speed_proc`, `pmac_cpu_freqs[]`, and the multiple backend setters such as `pmu_set_cpu_speed()`, `gpios_set_cpu_speed()`, `dfs_set_cpu_speed()`, `cpu_750fx_cpu_speed()`.
- Key logic: machine/CPU detection in `pmac_cpufreq_setup()` selects one backend and derives low/high frequencies from OF properties or runtime GPIO state. `pmac_cpufreq_target()` delegates to `do_set_cpu_speed()`, which also handles L3 cache quirks.
- Dependencies/configuration: extensive PowerPC/PowerMac platform hooks (`pmac_call_feature`, PMU, GPIOs, OF properties, low-level assembly helpers, cache SPRs, MPIC); driver is marked `CPUFREQ_NO_AUTO_DYNAMIC_SWITCHING` by default except some 7447A setups.
- Integration role: broad compatibility layer for older Apple hardware with two-state frequency control and custom suspend/resume handling.
- Risks: many board-specific heuristics and hard-coded machine checks; some transitions manipulate interrupts, caches, PMU, and sleep state directly; comments acknowledge the implementation is messy and should be split by hardware type.
- Study notes: first identify which backend a given machine uses via `pmac_cpufreq_setup()`. Then read only that backend’s setter/getter path; otherwise the file is easy to over-read.
