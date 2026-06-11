# Research: sources/bpf-next/arch/x86/kernel/cpu/zhaoxin.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/zhaoxin.c`
Implements Zhaoxin early/init-time capability enablement and detection. Key logic lives in `init_zhaoxin_cap()`, `early_init_zhaoxin()`, `init_zhaoxin()`, and the `zhaoxin_cpu_dev` registration; it toggles ACE/RNG units via `MSR_ZHAOXIN_FCR57`, sets TSC and REP_GOOD-style capabilities, probes architectural perfmon, and initializes Intel-style cache/feature-control state. Dependencies include CPUID leaf `0xC0000001`, MSR access, generic Intel cache init helpers, `init_ia32_feat_ctl()`, and `CONFIG_X86_64`/`CONFIG_X86_32`. Integration role is vendor bring-up with feature normalization; risks are vendor MSR writes that enable hardware blocks and partial reuse of Intel-oriented helpers on a non-Intel vendor. Study note: topology for Zhaoxin falls back elsewhere to legacy parsing, but feature enablement is here.
