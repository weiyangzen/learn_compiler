# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_cmd.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_cmd.c`
Purpose: serialized command submission path from driver to device firmware/backend. It writes requests into a shared command slot, rings a register, waits for a completion interrupt, and validates the response code.

Important symbols: `PVRDMA_CMD_TIMEOUT`, `pvrdma_cmd_post()`, and `pvrdma_cmd_recv()`. `cmd_sema` enforces single in-flight command semantics; `cmd_lock` protects shared command/response slots.

Dependencies/integration: uses the slot pointers and completion in `struct pvrdma_dev`, plus register offsets from `pvrdma_dev_api.h`. All object-management code funnels backend RPCs through this file.

Risks/study notes: timeout and `-ERESTARTSYS` both become `-ETIMEDOUT`, which simplifies callers but loses detail. `BUILD_BUG_ON(sizeof(union pvrdma_cmd_req) != sizeof(struct pvrdma_cmd_modify_qp))` shows the union size assumption depends on `modify_qp` being the largest request.
