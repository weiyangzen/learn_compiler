# Research: sources/bpf-next/arch/hexagon/kernel/kgdb.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/kgdb.c`
Purpose: KGDB register mapping and trap notifier integration. Key items: `dbg_reg_def[]` maps GDB register names to `pt_regs` offsets, `arch_kgdb_ops.gdb_bpt_instr` encodes `trap0(#0xDB)`, get/set helpers copy register values, and notifier-based exception entry hooks into `notify_die`. Dependencies/integration: tied directly to `pt_regs`, trap handling, and `task_pt_regs()`. Risks/study: comments say parts are “not yet working”; sleeping-thread register export is intentionally incomplete.
