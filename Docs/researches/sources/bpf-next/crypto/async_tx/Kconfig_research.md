# Research: sources/bpf-next/crypto/async_tx/Kconfig

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/async_tx/Kconfig`
- Purpose: Kconfig switches for the async transfer/RAID offload helpers.
- Important configuration: `ASYNC_CORE` is the base; `ASYNC_MEMCPY`, `ASYNC_XOR`, `ASYNC_PQ`, and `ASYNC_RAID6_RECOV` layer capabilities; `ASYNC_TX_DISABLE_PQ_VAL_DMA` and `ASYNC_TX_DISABLE_XOR_VAL_DMA` force software validation paths.
- Dependencies/integration: options select lower layers like `XOR_BLOCKS`, `ASYNC_PQ`, and `ASYNC_XOR`, controlling which files in `crypto/async_tx/Makefile` build.
- Risks: the disable flags can materially change runtime behavior and performance by bypassing DMA validation support.
- Study notes: this subsystem is really a DMA-acceleration abstraction for memory/parity operations, not a cryptography primitive despite living under `crypto/`.
