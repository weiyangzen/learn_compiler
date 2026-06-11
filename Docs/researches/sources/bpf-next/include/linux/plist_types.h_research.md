# Research: sources/bpf-next/include/linux/plist_types.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/plist_types.h`
Purpose: raw type definitions backing `plist.h`. Key symbols: `struct plist_head { struct list_head node_list; }` and `struct plist_node { int prio; struct list_head prio_list, node_list; }`. Integration role is splitting types from API helpers for include hygiene. Risks/study: minimal but ABI-relevant to any code embedding `plist_node`.
