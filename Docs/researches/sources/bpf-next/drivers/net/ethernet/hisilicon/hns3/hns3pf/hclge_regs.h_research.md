# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_regs.h

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_regs.h`
Purpose: small public header for PF register-dump APIs.

Important symbols/configuration: prototypes for `hclge_query_bd_num_cmd_send`, `hclge_get_regs_len`, and `hclge_get_regs`.

Dependencies: `linux/types.h` and `hclge_comm_cmd.h` for `struct hclge_desc`; forward declarations for `hnae3_handle` and `hclge_dev`.

Integration role: exposes the diagnostic dump entry points to the rest of the driver without leaking the TLV implementation details.

Risks: the header is simple, but the signatures imply callers must allocate a buffer of exactly `hclge_get_regs_len()` bytes and accept that `hclge_get_regs()` is write-only with no returned filled-length.

Study notes: this is the top of the register dump API surface; all substantive format knowledge lives in `hclge_regs.c`.
