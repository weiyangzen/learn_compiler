# Research: sources/bpf-next/arch/x86/kernel/cpu/intel.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/intel.c`
- Purpose: Intel vendor CPU setup covering early feature sanitization, errata workarounds, topology/TLB/cache related adjustments, TME detection, FEAT_CTL init, misc MSR feature programming, and final CPU capability shaping.
- Important symbols: `early_init_intel()`, `init_intel()`, `intel_unlock_cpuid_leafs()`, `probe_xeon_phi_r3mwait()`, `detect_tme_early()`, `init_intel_misc_features()`, `intel_detect_tlb()`, and registered `intel_cpu_dev`; large static tables include `spectre_bad_microcodes[]` and `zmm_exclusion_list[]`.
- Dependencies/config: heavy use of vendor/family/model constants, CPUID/MSR helpers, `CONFIG_X86_32` vs `CONFIG_X86_64`, `resctrl_cpu_detect()`, `init_ia32_feat_ctl()`, `intel_init_thermal()`, `split_lock_init()`, and exported misc-feature shadow state.
- Integration role: this is the main Intel per-CPU init path registered via `cpu_dev_register()`. It feeds later subsystems by setting cpufeatures/bugs such as `PREFER_YMM`, `CPUID_FAULT`, `RING3MWAIT`, `LFENCE_RDTSC`, and clearing broken ones like `PAT`, `PGE`, `REP_GOOD`, or `PSE`.
- Risks/study notes: many capabilities are overridden by BIOS-controlled MSRs, not just CPUID; early microcode version gates speculation bits and huge-page support on specific SKUs; FEAT_CTL handling is delegated to `feat_ctl.c`, so virtualization/SGX readiness is finalized late in `init_intel()` rather than by bare CPUID.
