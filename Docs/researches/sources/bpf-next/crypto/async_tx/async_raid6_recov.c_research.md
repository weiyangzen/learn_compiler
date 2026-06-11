# Research: sources/bpf-next/crypto/async_tx/async_raid6_recov.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/async_tx/async_raid6_recov.c`
- Purpose: asynchronous RAID6 reconstruction helpers for two missing data blocks or one data plus P block.
- Important symbols: `async_sum_product()` and `async_mult()` are small DMA-or-CPU helpers over GF arithmetic; `async_raid6_2data_recov()` dispatches to special-case paths `__2data_recov_4()`, `__2data_recov_5()`, or general `__2data_recov_n()` depending on how many good sources remain; `async_raid6_datap_recov()` recovers one data block plus P.
- Dependencies/integration: built on async_tx memcpy/xor/PQ primitives and RAID6 GF tables (`raid6_gfexp`, `raid6_gfinv`, `raid6_gfmul`); synchronous fallback uses `raid6_2data_recov()` / `raid6_datap_recov()`.
- Risks: the code mutates `blocks[]` / `offs[]` temporarily to reuse parity generation paths, so reasoning about aliasing matters; recovery assumes callers provide `submit->scribble` for preserving block-array content in fallback paths.
- Study notes: this file is algorithmically denser than the rest of async_tx; the named helpers correspond to classic RAID6 recovery equations over GF(2^8).
