# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_tm.h

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_tm.h`
Purpose: TM/public control header defining command payload layouts, shaping field encodings, pause/PFC constants, and exported TM APIs.

Important symbols/configuration: command structs for qset/priority/PG mappings and shaping, bitfield macros for qset ID packing and shaper parameter packing, pause defaults, backpressure group geometry, and query/update function prototypes.

Dependencies: `hnae3.h` for queue/TC constants and generic bitfield helpers.

Integration role: shared contract between TM implementation and callers. It also encodes firmware-facing struct layouts for command descriptors, so it doubles as a transport ABI header.

Risks: packed field semantics are implicit in macros like `HCLGE_TM_QS_ID_*` and `hclge_tm_set_field`; misuse causes silent misprogramming. Consumers must know which opcodes are valid for getter helpers like `hclge_tm_get_pri_shaper` and `hclge_tm_get_pg_shaper`.

Study notes: read this alongside `hclge_tm.c`; the struct names map one-to-one to command opcodes there. The qset ID conversion comments are especially important for devices with extended qset numbering.
