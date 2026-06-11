# Research: sources/bpf-next/drivers/soc/qcom/cmd-db.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/qcom/cmd-db.c`
- Purpose: reader for Qualcomm Command DB stored in reserved memory, exposing lookup helpers by resource ID/address.
- Important symbols: on-memory structures `cmd_db_header`, `rsc_hdr`, `entry_header`; exported APIs `cmd_db_ready()`, `cmd_db_read_addr()`, `cmd_db_read_aux_data()`, `cmd_db_match_resource_addr()`, `cmd_db_read_slave_id()`.
- Dependencies/integration: probe maps a reserved-memory region from DT compatible `qcom,cmd-db`, validates magic, and exposes data through global singleton `cmd_db_header`. Optional debugfs dump prints parsed contents.
- Risks: all lookups depend on a single global pointer and implicit immutability of the reserved region. There is no bounds-check logic beyond trusting header counts/offsets in the shared memory image, so correctness relies on firmware-provided layout being valid.
- Study notes: resource IDs are fixed 8-byte fields matched with `strtomem_pad()`. VRM address comparison intentionally masks per-resource sub-address offsets.
