# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_abi.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_abi.h`
Purpose: userspace/kernel ABI definition for usNIC uverbs. Important symbols: `USNIC_UVERBS_ABI_VERSION = 4`, transport enum, `usnic_transport_spec`, `usnic_ib_create_qp_cmd`, and `usnic_ib_create_qp_resp` with VF ID, BAR address/length, queue indices, and transport type. Dependencies/integration: `usnic_ib_verbs.c` copies these structs across `ib_udata`; ABI exposes hardware queue/resource indices directly rather than abstract queue handles. Risks/study notes: array bounds are hard-coded (`MAX_WQS/RQS/CQS`), reserved padding suggests ABI extensibility, and BAR bus address exposure makes mmap semantics part of the contract.
