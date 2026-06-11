# Research: sources/bpf-next/arch/loongarch/kernel/kdebugfs.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/kdebugfs.c`
Purpose: debugfs controls for implementation-specific CPU knobs in `IMPCTL1`, specifically store-fill-buffer state and load/store ordering mode. Important symbols are `arch_debugfs_dir`, `sfb_*` and `tso_*` file ops, and `arch_kdebugfs_init()`. Dependencies include debugfs, per-CPU CSR writes via `on_each_cpu`, `CPUCFG3` capability bits, and IMPCTL1 field macros. Integration role: operator/debug interface for changing CPU behavior at runtime across all CPUs. Risks/study notes: input validation is numeric but sparse; writes act system-wide and synchronously, so this is powerful low-level debug plumbing rather than stable ABI.
