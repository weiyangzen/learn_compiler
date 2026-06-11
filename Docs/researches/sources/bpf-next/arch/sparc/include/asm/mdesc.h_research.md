# Research: sources/bpf-next/arch/sparc/include/asm/mdesc.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/mdesc.h`
- Purpose: machine-description API for sun4v systems.
- Key symbols/config: grab/release discipline via `struct mdesc_handle`, node/arc iteration helpers, property accessors, notifier registration, `union md_node_info`, CPU/page-size fill helpers, and `sun4v_mdesc_init()`.
- Dependencies/integration: depends on `cpumask` and PROM types; used by CPU enumeration, virtual device discovery, and sun4v topology setup.
- Risks/study notes: returned property/name pointers are explicitly only valid inside a `mdesc_grab()` / `mdesc_release()` critical section; callers must copy data they keep.
