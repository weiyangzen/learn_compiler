# Research: sources/bpf-next/arch/x86/kernel/cpu/cpuid-deps.c

Source group: `group-000924-ca0f5f366778`
Grouped report: `Docs/researches/groups/group-000924-ca0f5f366778_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/cpuid-deps.c`
- Purpose: enforces dependency relationships among CPUID-exposed features and propagates capability clearing through those dependency chains.
- Important symbols: `struct cpuid_dep`, the `cpuid_deps[]` table, `do_clear_cpu_cap()`, `setup_clear_cpu_cap()`, and `check_cpufeature_deps()`.
- Dependency model: features like `AVX` depend on `XSAVE`, `AVX512*` on `AVX512F/VL`, `AMX*` on `XFD/AMX_TILE`, `SHSTK` on `XSAVES`, `FRED` on `LKGS`, and `LASS` on `SMAP`. The table is used both to auto-clear derived features and to warn if an impossible combination remains enabled.
- Integration role: `common.c` calls `check_cpufeature_deps()` during CPU init and uses `setup_clear_cpu_cap()` / `clear_cpu_cap()` when parsing boot options or canonicalizing vendor features. Clearing on the boot CPU also updates `cpu_caps_cleared` so later reprobes inherit the decision.
- Dependencies: uses global feature-name tables `x86_cap_flags` / `x86_bug_flags`, `boot_cpu_data`, and `alternatives_patched` warning logic when clearing a live boot feature.
- Risks: the table is policy-critical. Missing dependencies can leave nonsensical feature combinations; overly aggressive dependencies can silently disable large instruction families. `X86_FEATURE_XMM3` appears twice in the table, which is harmless but worth noticing while auditing.
- Study notes: this file explains why `clearcpuid=` or vendor sanitization can cascade into many other disabled features.
