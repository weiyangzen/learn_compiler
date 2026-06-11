# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_cmd.h

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_cmd.h`
- Purpose: public command-layer interface and the shared structs/enums that describe firmware status codes, device limits, adapter identity, and HCA/IB init parameters.
- Important symbols: `MTHCA_MAILBOX_SIZE`, `MTHCA_CMD_STAT_*`, `DEV_LIM_FLAG_*`, `struct mthca_mailbox`, `struct mthca_dev_lim`, `struct mthca_adapter`, `struct mthca_init_hca_param`, `struct mthca_init_ib_param`, `struct mthca_set_ib_param`.
- Dependencies: RDMA verbs types and opaque `mthca_icm`/device structs from other headers.
- Integration role: shared contract between initialization/resource-management code and the implementation in `mthca_cmd.c`.
- Risks: many fields directly mirror firmware encodings and are consumed by offset-based unpackers; size/meaning differences between Tavor and Arbel are represented in unions and comments rather than type separation.
- Study notes: `struct mthca_dev_lim` already normalizes many raw firmware values into counts/sizes the rest of the driver can use without re-decoding the mailbox layout.
