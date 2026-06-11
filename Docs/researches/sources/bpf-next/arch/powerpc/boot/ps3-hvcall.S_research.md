# Research: sources/bpf-next/arch/powerpc/boot/ps3-hvcall.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/ps3-hvcall.S`
Purpose: PS3 hypervisor-call marshaling between 32-bit wrapper code and 64-bit LV1 ABI. Key symbols: macros for loading/storing 64-bit args, wrapper exports like `lv1_get_logical_ppe_id`, `lv1_get_repository_node_value`, `lv1_panic`. Dependencies: PPC64 hvcall instruction encoding and PS3 calling convention. Role: lets `ps3.c` issue LV1 calls from the 32-bit bootwrapper. Risks/study: register/stack marshaling is exacting and any calling-convention drift would be catastrophic.
