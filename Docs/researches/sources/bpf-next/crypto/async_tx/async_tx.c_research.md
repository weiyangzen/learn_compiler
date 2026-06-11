# Research: sources/bpf-next/crypto/async_tx/async_tx.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/async_tx/async_tx.c`
- Purpose: core async_tx chaining/submission logic that routes dependent DMA transactions, handles same-channel chaining vs channel switches, and provides callback triggering and quiescing.
- Important symbols: under `CONFIG_DMA_ENGINE`, module init/exit holds a DMA-engine ref; `__async_tx_find_channel()` prefers the dependent transaction’s channel if it supports the requested capability; `async_tx_submit()` is the main dependency-aware submitter; `async_trigger_callback()` creates an interrupt descriptor when possible; `async_tx_quiesce()` waits for completion and ACKs.
- Dependencies/integration: tightly coupled to DMA-engine descriptor parent/next chaining helpers (`txd_*`) and async_tx flags like `ASYNC_TX_ACK`.
- Risks: correctness depends on descriptor lock ordering and parent/next invariants; synchronous fallback in `async_trigger_callback()` and `async_tx_quiesce()` can panic on DMA errors.
- Study notes: the key concept is that async_tx builds dependency graphs across DMA descriptors while preserving a synchronous fallback path when hardware or descriptor types are unavailable.
