# Research: sources/bpf-next/arch/um/include/shared/registers.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/registers.h`
- Purpose: host-register helper declarations.
- Important symbols: `init_pid_registers()`, `get_safe_registers()`, `get_fp_registers()`, `put_fp_registers()`.
- Dependencies/integration: used during exec/thread creation and signal/trap handling.
- Risks/study notes: FPU and GP register save/restore details are hidden behind this narrow API.
