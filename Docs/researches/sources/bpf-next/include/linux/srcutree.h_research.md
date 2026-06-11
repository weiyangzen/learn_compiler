# Research: sources/bpf-next/include/linux/srcutree.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/srcutree.h`
- Purpose / key symbols / deps: full tree SRCU backend. Defines `srcu_ctr`, per-CPU `srcu_data`, combining-tree `srcu_node`, update-side `srcu_usage`, full `srcu_struct`, static-definition macros (including module special-case metadata), fast-reader inline implementations, and flavor checking hook `__srcu_check_read_flavor()`.
- Integration / risks / study notes: this backend exposes the real scalability machinery: per-CPU counters, callback queues, combining tree, GP sequencing, barrier state, and delayed/irq work. Risks include complex state-machine transitions (`SRCU_SIZE_*`, GP state bits), reliance on implicit RCU read-side protection in fast paths, and ABI/tooling relevance through per-CPU/static initializers and special linker section `___srcu_struct_ptrs` for modules.
