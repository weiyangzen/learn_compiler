# Research: sources/bpf-next/arch/hexagon/kernel/vm_vectors.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/vm_vectors.S`
Purpose: VM event vector tables. Key items: `_K_provisional_vec` mostly loops except one `VMRTE` slot, and `_K_VM_event_vector` dispatches reset/machcheck/genex/debug/trap0/interrupt events to the assembly entry stubs. Dependencies/integration: installed by `head.S` then `setup.c`. Risks/study: reserved vector slots intentionally loop forever.
