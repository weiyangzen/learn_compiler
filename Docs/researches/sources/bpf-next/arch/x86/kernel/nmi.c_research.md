# Research: sources/bpf-next/arch/x86/kernel/nmi.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/nmi.c`
- Purpose: core x86 NMI dispatch/entry code. It multiplexes NMI types (`NMI_LOCAL`, `NMI_UNKNOWN`, `NMI_SERR`, `NMI_IO_CHECK`), tracks per-CPU stats, handles nested/back-to-back NMIs, and integrates crash/panic paths.
- Important symbols/config: `struct nmi_desc`, `struct nmi_stats`, `nmi_handle()`, `default_do_nmi()`, `exc_nmi`, `set_emergency_nmi_handler()`, `ignore_nmis`, `unknown_nmi_panic`, `panic_on_unrecovered_nmi`, `panic_on_io_nmi`, `nmi_longest_ns`. `CONFIG_NMI_CHECK_CPU`, `CONFIG_X86_FRED`, `CONFIG_KVM_INTEL`, `CONFIG_X86_32` materially change behavior.
- Dependencies/integration: hooks into tracepoints (`trace/events/nmi.h`), RCU list traversal for handler chains, microcode NMI handlers, SEV-ES entry/exit handling, `irqentry_nmi_enter/exit`, crash IPI callback path from reboot/panic code, and platform NMI reason port access via `x86_platform.get_nmi_reason()`.
- Risks: highly concurrency-sensitive. The back-to-back/swallow logic intentionally trades correctness of “real unknown NMI” reporting for dropped-edge mitigation; nested NMI state machine (`NMI_NOT_RUNNING/EXECUTING/LATCHED`) and CR2/DR7 preservation are easy regression points. Emergency handler visibility relies on `smp_wmb()`.
- Study notes: follow the flow `exc_nmi -> default_do_nmi -> nmi_handle`. The FRED path is much simpler because CR2/DR6 stack semantics and NMI unblocking differ from legacy IDT entry.
