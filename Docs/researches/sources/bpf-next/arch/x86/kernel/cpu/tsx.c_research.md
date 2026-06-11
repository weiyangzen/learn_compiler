# Research: sources/bpf-next/arch/x86/kernel/cpu/tsx.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/tsx.c`
Controls Intel TSX policy, including boot-time command-line parsing and per-CPU MSR programming. Key symbols are `tsx_ctrl_state`, `tsx_disable()`, `tsx_enable()`, `tsx_clear_cpuid()`, `tsx_dev_mode_disable()`, `tsx_init()`, and `tsx_ap_init()`, with policy states spanning auto/on/off/not-supported and RTM-always-abort. Dependencies include CPU bug/feature detection (`X86_BUG_TAA`, `X86_FEATURE_MSR_TSX_CTRL`, `X86_FEATURE_RTM_ALWAYS_ABORT`, etc.), arch capability MSR reads, and `early_param("tsx", ...)`. Integration role is security-sensitive feature gating during BSP and AP init; risks are late microcode changing hardware semantics after boot, CPUID/user ABI consistency concerns, and multiple MSR control paths depending on model/microcode level. Study note: the long comment explains why CPUID feature bits are not freely rewritten after boot.
