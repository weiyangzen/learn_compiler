# Research: sources/bpf-next/include/linux/nodemask.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nodemask.h`
- Purpose: bitmap-based nodemask API for representing sets of NUMA nodes.
- Key symbols: node set/clear/test macros, logical operations, iteration macros, parse/remap helpers, node-state enums/maps, scratch allocation helpers.
- Dependencies/integration: built on generic bitmap ops and `nodemask_t` from `nodemask_types.h`; foundational for NUMA policy and topology code.
- Risks/study notes: macro-heavy API hides inline bitmap calls; behavior bifurcates sharply for `MAX_NUMNODES == 1`; node-state maps are global shared state.
