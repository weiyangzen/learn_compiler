# Research: sources/bpf-next/arch/x86/kernel/tsc_msr.c

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/tsc_msr.c`
Purpose: enumerates CPU/TSC frequency from MSRs for specific Intel Atom-family SoCs where timer-based calibration is weak or unavailable.

- Important symbols: `struct freq_desc`, `struct muldiv`, SoC tables `freq_desc_*`, CPU match table `tsc_msr_cpu_ids`, exported helper `cpu_khz_from_msr()`.
- Implementation: reads ratio from `MSR_PLATFORM_INFO` or `MSR_IA32_PERF_STATUS`, reads frequency selector from `MSR_FSB_FREQ`, then computes reference/bus frequency via either exact fixed frequencies or a simplified PLL multiplier/divider model.
- Dependencies: `x86_match_cpu()`, MSR helpers, Intel family IDs, `lapic_timer_period`, and TSC feature forcing via `setup_force_cpu_cap()`.
- Integration role: used by early TSC calibration code in `tsc.c`; marks `X86_FEATURE_TSC_KNOWN_FREQ` and `X86_FEATURE_TSC_RELIABLE`, which suppress later watchdog/refinement behavior.
- Risks: table-driven mapping is SoC-specific and fragile if a new `MSR_FSB_FREQ` index appears; unknown indices log an error and produce zero frequency.
- Study notes: compare `use_msr_plat` vs `MSR_IA32_PERF_STATUS` paths and note that `TSC_REFERENCE_KHZ` is a modeling constant, not a measured crystal.
