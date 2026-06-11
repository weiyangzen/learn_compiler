# Research: sources/bpf-next/arch/x86/kernel/cpu/centaur.c

Source group: `group-000924-ca0f5f366778`
Grouped report: `Docs/researches/groups/group-000924-ca0f5f366778_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/centaur.c`
- Purpose: vendor-specific init for Centaur/VIA CPUs, including feature enablement, cache initialization, MTRR emulation flags, legacy model naming, and some 32-bit-only tuning.
- Important symbols: `init_c3()`, `early_init_centaur()`, `init_centaur()`, and the registered `centaur_cpu_dev`. Hardware control uses `MSR_VIA_FCR`, `MSR_VIA_RNG`, and `MSR_IDT_FCR1`.
- Feature handling: enables ACE crypto and RNG units when CPUID/MSR says they exist but are disabled, sets `X86_FEATURE_REP_GOOD`, `X86_FEATURE_CONSTANT_TSC`, `X86_FEATURE_NONSTOP_TSC`, `X86_FEATURE_LFENCE_RDTSC`, and on 32-bit may emulate MTRRs via `X86_FEATURE_CENTAUR_MCR`.
- Dependencies: generic cache initialization via `init_intel_cacheinfo()`, IA32 feature-control init via `init_ia32_feat_ctl()`, CPUID leaf 10 for perfmon detection, and 32-bit-only legacy cache sizing via `centaur_size_cache()`.
- Integration role: registered through `cpu_dev_register()`, so `common.c` picks it during vendor identification and runs `c_early_init` / `c_init` during CPU discovery.
- Risks: much of the logic is family/model/stepping specific and conditionally compiled for 32-bit, so behavior differs substantially by kernel build. Several paths mutate hardware enable bits directly through MSRs.
- Study notes: this is a compact example of the `cpu_dev` vendor hook model. Focus on how it canonicalizes vendor quirks into generic `x86_capability` bits that the rest of the x86 code can consume.
