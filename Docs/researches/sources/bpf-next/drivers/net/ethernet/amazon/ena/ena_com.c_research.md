# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_com.c

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_com.c`
- Purpose: ENA communication layer implementation for admin queues, async event queues, IO queue creation/destruction, MMIO readless support, RSS configuration, LLQ setup, host attributes, stats retrieval, interrupt moderation, and PHC access.
- Important symbols: `ena_com_execute_admin_command()`, `ena_com_admin_init()/destroy()`, `ena_com_create_io_queue()/destroy_io_queue()`, `ena_com_get_dev_attr_feat()`, `ena_com_config_dev_mode()`, `ena_com_rss_init()`, `ena_com_dev_reset()`, `ena_com_phc_*()`, and the internal completion-context machinery around `struct ena_comp_ctx`.
- Dependencies: `ena_com.h`, DMA-coherent memory, MMIO register definitions, admin descriptor ABI from `ena_admin_defs.h`, queue descriptor types from other ENA headers, and kernel completion/spinlock/time helpers.
- Integration role: this is the driver’s device-facing core. Higher layers prepare contexts and buffers; `ena_com.c` turns them into admin/IO queue state, MMIO doorbells, and DMA-backed control structures.
- Risks: many failure paths transition `admin_queue->running_state` to false, so recovery logic must be robust; polling and interrupt completion modes share state and need precise ordering; readless MMIO and PHC both busy-wait under spin protection and are sensitive to timeout tuning; several allocation paths retry the same allocator call immediately, which does not add resilience.
- Study notes: read in layers: admin queue setup/submission/completion first, then IO queue creation, then feature negotiation (`get_feature`, LLQ, RSS, PHC). The code is heavily feature-gated by `supported_features` and `capabilities`.
