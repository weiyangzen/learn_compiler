# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_cq.c

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_cq.c`
Purpose: completion queue lifecycle, lookup, event dispatch, and CQ bank selection.

Important symbols: `hns_roce_get_cq_bankid_for_uctx()` and `put_cq_bankid_for_uctx()` implement HIP09-era per-ucontext bank load balancing. `alloc_cqn()` allocates bank-local IDs and encodes bank ID in low 2 bits. `alloc_cqc()` allocates HEM storage, stores the CQ in `cq_table.array`, and issues `CREATE_CQC`. `hns_roce_create_cq()` validates attrs, parses userspace command, allocates MTR buffer, optional record DB, CQN, and hardware context; destroy path unwinds the reverse order. `hns_roce_cq_completion()` and `hns_roce_cq_event()` dispatch completion and async-error notifications.

Dependencies: RDMA uverbs/udata, command mailbox code, HEM/MTR code, doorbell allocation, IRQ synchronization, xarray/IDA infrastructure.

Integration role: this is the primary CQ implementation underneath the RDMA `ib_cq` API.

Risks/study notes: `free_cqc()` waits for IRQ handlers via `synchronize_irq()` and refcount/completion, so teardown safety depends on correct refcount increments in async paths. CQ numbers are masked by `num_cqs - 1` on lookup, implying `num_cqs` should be power-of-two or hardware-issued CQN values should already fit that pattern.
