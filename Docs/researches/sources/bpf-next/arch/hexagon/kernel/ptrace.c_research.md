# Research: sources/bpf-next/arch/hexagon/kernel/ptrace.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/ptrace.c`
Purpose: ptrace/regset implementation. Key items: optional single-step toggles, `genregs_get()` and `genregs_set()` map between `pt_regs` and `user_regs_struct` order, `hexagon_user_view` exposes one `PRSTATUS` regset, `ptrace_disable()` clears single-step, and `arch_ptrace()` delegates to generic request handling. Dependencies/integration: uses `membuf`, regset helpers, `task_pt_regs`, and `pt_*` accessors. Risks/study: writeback intentionally ignores `cause`/`badva`; `vmpsp` is manually synchronized from `r29` after regset writes.
