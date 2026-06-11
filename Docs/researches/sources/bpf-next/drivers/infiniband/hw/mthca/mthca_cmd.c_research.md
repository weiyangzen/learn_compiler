# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_cmd.c

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_cmd.c`
- Purpose: firmware command transport layer for mthca, supporting polling or event-driven completion, mailbox management, and many concrete FW commands.
- Important symbols: HCR register offsets, full opcode enum (`CMD_*`), time-class constants, `struct mthca_cmd_context`, `mthca_cmd_post_*()`, `mthca_cmd_poll()`, `mthca_cmd_wait()`, mailbox alloc/free, and all command wrappers like `mthca_QUERY_FW()`, `mthca_INIT_HCA()`, `mthca_MODIFY_QP()`, `mthca_MAD_IFC()`.
- Dependencies: `mthca_dev.h`, `mthca_config_reg.h`, `mthca_cmd.h`, `mthca_memfree.h`, MMIO accessors, DMA pool mailboxes, command EQ events via `mthca_cmd_event()`.
- Integration role: central ABI boundary to device firmware; every major subsystem uses it to discover capabilities, map ICM, transition objects, and issue management operations.
- Risks: correctness depends on exact mailbox field offsets and endianness macros; polling/event mode transition uses semaphores and token freelists; timeouts return `-EBUSY`, so late completions must be tolerated.
- Study notes: `mthca_cmd_post_dbell()` is an alternate fast path if firmware advertises command doorbells and the module parameter `fw_cmd_doorbell` is enabled; `mthca_QUERY_DEV_LIM()` is the main decoder for hardware limits and capability flags.
