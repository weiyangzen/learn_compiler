# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_eqs.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_eqs.h`
Declares EQ types, queue sizing constants, element formats, callback signatures, and AEQ/CEQ container structs. Key symbols are `struct hinic3_eq`, `struct hinic3_aeq_elem`, event enums, default queue lengths, and init/free/register APIs. It integrates the event subsystem with hwdev and higher-level users like mailbox/cmdq/NIC; risks are large default lengths (`0x10000`) and fixed array capacities that must match hardware limits. Study note: this header is the semantic map for how AEQ and CEQ are differentiated in the implementation.
