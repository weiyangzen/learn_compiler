# Research: sources/bpf-next/include/dt-bindings/soc/ti,sci_pm_domain.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/soc/ti,sci_pm_domain.h`
TI SCI power-domain share-mode constants: `TI_SCI_PD_EXCLUSIVE` and `TI_SCI_PD_SHARED`. The file encodes policy/ownership semantics for PM domain requests, not domain identities. Study note: the convention uses `1` for exclusive and `0` for shared, which is easy to invert if treated as a boolean “shared” flag.
