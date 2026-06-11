# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_rcfw.h

Source group: `group-001973-36d7250b46ca`
Grouped report: `Docs/researches/groups/group-001973-36d7250b46ca_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/qplib_rcfw.h`
- Purpose: definitions for the RCFW channel: BAR offsets, queue sizes, cookie layout, command/response bookkeeping structs, and helpers for building/sizing command entries.
- Important symbols/configuration: `RCFW_COMM_*` and `RCFW_DBR_*` describe hardware mailbox/BAR locations; `RCFW_CMD_NON_BLOCKING_SHADOW_QD`, `BNXT_QPLIB_CMDQE_MAX_CNT`, and `BNXT_QPLIB_CREQE_MAX_CNT` size the transport; `struct bnxt_qplib_rcfw`, `bnxt_qplib_cmdq_ctx`, `bnxt_qplib_creq_ctx`, and `bnxt_qplib_crsqe` define runtime state; `bnxt_qplib_get_cmd_slots()` / `bnxt_qplib_set_cmd_slots()` handle normal vs TLV commands.
- Dependencies: includes `qplib_tlv.h` and assumes firmware base structs like `cmdq_base`/`creq_base` from the HSI. Consumers elsewhere fill `bnxt_qplib_cmdqmsg` and use the public send/channel-init APIs declared here.
- Integration role: this header is the contract for all slow-path command traffic. It also exposes shared status/flag conventions such as `FIRMWARE_INITIALIZED_FLAG`, `FIRMWARE_STALL_DETECTED`, and `ERR_DEVICE_DETACHED`, which shape cleanup logic in `main.c` and command callers.
- Risks: cookie encoding steals the high bit for “blocking” and limits usable cookie space. `map_qp_id_to_tbl_indx()` reserves the final table slot for QP1 and hashes all other IDs modulo `qp_tbl_size - 2`, so correctness depends on the chosen table size and collision discipline in callers. Timeout constants are hard-coded policy here.
- Study notes: understand the slot helpers before reading `qplib_rcfw.c`; command-size handling differs for TLV and non-TLV requests. The struct fields in `bnxt_qplib_rcfw` are a good checklist for what must be valid before any firmware command can succeed.
