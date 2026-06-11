# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/tx_common.h

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/tx_common.h`
Declares the shared Siena TX queue API and the inline predicate `efx_tx_buffer_in_use()`. Its integration role is purely contractual between the fast path in `tx.c` and the queue/mapping backend in `tx_common.c`. Study note: `efx_tx_buffer_in_use()` treats option descriptors as live even when `len == 0`, which matters for completion/error-path logic.
