# Research: sources/bpf-next/arch/x86/include/asm/cpu.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cpu.h`
- Purpose: CPU-management declarations for x86-specific init, detection, and split-lock/bus-lock handling.
- Important symbols: `cpu_physical_id()` fallback, `soft_restart_cpu()`, `ap_init_aperfmperf()`, `mwait_usable()`, `x86_family/model/stepping()`, split-lock handlers, `init_ia32_feat_ctl()`, `cet_disable()`, microcode helpers, `cpus_stop_mask`.
- Dependencies/integration: used by CPU hotplug, init, exception handling, CET, and microcode update code.
- Risks/study notes: many helpers are config-gated stubs; split-lock path touches exception/pt_regs handling, so it is security/perf sensitive.
