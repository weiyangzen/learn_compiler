# Research: sources/bpf-next/arch/hexagon/include/asm/ptrace.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/ptrace.h`
Purpose: kernel ptrace-facing helpers. Key items: declares `regs_query_register_offset/name`, defines `current_pt_regs()` from `current_thread_info() + THREAD_SIZE`, and enables single-step when `CONFIG_HEXAGON_ARCH_VERSION >= 4`. Dependencies/integration: wraps `uapi/asm/ptrace.h` and feeds tracing/kprobes/kgdb. Risks/study: single-step availability is compile-time arch-version gated.
