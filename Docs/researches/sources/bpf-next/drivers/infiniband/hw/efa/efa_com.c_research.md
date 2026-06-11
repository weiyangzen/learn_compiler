# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_com.c

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_com.c`
- Purpose: EFA communication layer that initializes admin/AENQ/EQ rings, submits admin commands, matches completions to contexts, handles interrupts/polling, performs readless MMIO register reads, validates device/controller versions, and issues device reset/EQ admin commands.
- Key symbols/configuration: constants `ADMIN_CMD_TIMEOUT_US`, `EFA_ASYNC_QUEUE_DEPTH`, `EFA_ADMIN_QUEUE_DEPTH`, controller version triplet `EFA_CTRL_*`; private `efa_comp_ctx`; admin init helpers; `efa_com_cmd_exec()`; interrupt handlers; reset/version/DMA-width helpers; EQ init/destroy logic.
- Dependencies/integration: relies on `efa_admin_defs.h`/`efa_admin_cmds_defs.h` wire structs, `efa_regs_defs.h` bitfields and BAR offsets, coherent DMA queues, and RDMA logging helpers via `efa_dev`.
- Risks/study notes: command-ID routing assumes queue depth is power-of-two and embeds context ID in the low bits; timeouts clear `EFA_AQ_STATE_RUNNING_BIT`, effectively taking the admin queue offline; version validation visibly compares extracted controller fields against a separately encoded minimum, so that comparison path merits scrutiny; polling vs interrupt completion share the same completion parser, which is good for behavior parity.
