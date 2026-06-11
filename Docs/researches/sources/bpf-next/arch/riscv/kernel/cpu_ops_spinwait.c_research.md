# Research: sources/bpf-next/arch/riscv/kernel/cpu_ops_spinwait.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/cpu_ops_spinwait.c`
- Purpose: legacy spinwait-based secondary CPU bringup backend.
- Important symbols: `__cpu_spinwait_stack_pointer[]`, `__cpu_spinwait_task_pointer[]`, `cpu_update_secondary_bootdata()`, `spinwait_cpu_start()`.
- Dependencies: boot protocol in `head.S`, hartid-to-cpu mapping.
- Integration role: main hart writes stack/task pointers into shared arrays; spinning secondaries poll them and continue boot.
- Risks: hartid is used as an array index; comments explicitly call out failure for discontiguous or large hart numbering and discourage this method for S-mode platforms.
- Study notes: no firmware call is needed; startup completion is entirely by shared-memory publication plus polling.
