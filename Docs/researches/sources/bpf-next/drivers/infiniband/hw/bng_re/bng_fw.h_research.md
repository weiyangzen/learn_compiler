# Research: sources/bpf-next/drivers/infiniband/hw/bng_re/bng_fw.h

Source group: `group-001971-a737a52e5ce0`
Grouped report: `Docs/researches/groups/group-001971-a737a52e5ce0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_fw.h`
Purpose: firmware-channel constants, state structures, and inline helpers shared by `bng_fw.c` and higher layers.

Important symbols/configuration: BAR/doorbell constants like `BNG_FW_COMM_BASE_OFFSET`, `BNG_FW_COMM_TRIG_OFFSET`, `BNG_FW_CREQ_DB_LEN`; queue sizes `BNG_FW_CREQE_MAX_CNT`, `BNG_FW_CMDQE_MAX_CNT`; `struct bng_re_cmdq_ctx`, `bng_re_creq_ctx`, `bng_re_crsqe`, `bng_re_rcfw`, `bng_re_cmdqmsg`; helper inlines `bng_re_rcfw_cmd_prep`, `bng_re_fill_cmdqmsg`, `bng_re_get_cmd_slots`, `bng_re_set_cmd_slots`.

Dependencies: HSI/TLV definitions (`cmdq_base`, `creq_base`, `roce_tlv`, event structs), queue/resource structures from `bng_res.h`.

Integration role: defines the firmware ABI-facing bookkeeping used for every command and completion. It is the structural contract between device lifecycle code and firmware transport code.

Risks: duplicated macro `BNG_FW_CREQ_ENTRY_POLL_BUDGET` appears twice; `bng_re_set_cmd_slots()` mutates `req->cmd_size`, so callers must understand it is destructive and use `bng_re_get_cmd_slots()` before mutation if needed.

Study notes: worth reading before `bng_fw.c` because the field layout explains cookie tracking, command sizing, and the meaning of `FIRMWARE_*` flags.
