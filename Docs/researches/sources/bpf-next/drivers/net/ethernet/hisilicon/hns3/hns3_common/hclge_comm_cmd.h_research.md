# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_cmd.h

Source group: `group-002464-8e01288a4315`
Grouped report: `Docs/researches/groups/group-002464-8e01288a4315_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_cmd.h`
- Purpose: shared command-queue ABI/header for HNS3 common code. It declares command flags, register offsets, opcodes, firmware return codes, capability bit positions, descriptor/ring/hardware structs, and public command helpers.
- Important symbols: `struct hclge_desc` is the hardware descriptor format; `struct hclge_comm_cmq_ring`, `struct hclge_comm_cmq`, and `struct hclge_comm_hw` model the command transport; `enum hclge_opcode_type` is the firmware command namespace; `struct hclge_comm_query_version_cmd` and `struct hclge_comm_firmware_compat_cmd` are concrete command payloads.
- Configuration/ABI details: `HCLGE_COMM_NIC_*` register constants define the CSQ/CRQ MMIO interface; `HCLGE_COMM_NIC_CMQ_DESC_NUM` fixes queue depth at 1024; `HCLGE_COMM_QUERY_CAP_LENGTH` fixes capability payload width at three `u32`s; `HCLGE_COMM_SEND_SYNC(flag)` treats `NO_INTR` as the sync indicator.
- Dependencies/integration: includes `hnae3.h` and exposes the shared API used by command, RSS, and stats modules. The inline `hclge_comm_write_dev`/`read_dev` helpers are the low-level MMIO abstraction every common module uses.
- Risks/study notes: enum values and struct field order are firmware-facing and must stay stable; the “sync means `NO_INTR`” convention is non-obvious and worth remembering when reading callers; capability bit positions are sparse and do not align 1:1 with local `HNAE3_DEV_CAP_BITS`, so the mapping tables in `hclge_comm_cmd.c` are required.
