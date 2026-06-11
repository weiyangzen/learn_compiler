# Research: sources/bpf-next/arch/sparc/kernel/mdesc.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/mdesc.c`
Purpose: sun4v machine-description loader, parser, notifier framework, `/dev/mdesc` exposure, and CPU/platform metadata extraction. Important symbols are `struct mdesc_handle`, `mdesc_grab()/mdesc_release()`, `mdesc_update()`, node/property/arc walkers (`mdesc_get_property()`, `mdesc_node_by_name()`, `mdesc_next_arc()`, `mdesc_arc_target()`), notifier registration, and CPU topology helpers (`mdesc_fill_in_cpu_data()`, `mdesc_get_page_sizes()`). Dependencies include sun4v HV call `sun4v_mach_desc`, refcounted handle lifetime, memblock/kmalloc allocation backends, OF helper `of_find_in_proplist()`, and SPARC CPU/trap metadata structures. Integration role: central sun4v topology/configuration source used by CPU setup, LDOM subsystems, and userspace readers of `/dev/mdesc`. Risks/study notes: notifier diffing is node-type-specific and only supports registered node classes in `md_node_ops_table`; the graph is cyclic, so helper recursion depth limits and back-arc traversal are deliberate safeguards.
