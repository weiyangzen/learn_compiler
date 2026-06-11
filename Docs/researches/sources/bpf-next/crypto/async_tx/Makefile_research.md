# Research: sources/bpf-next/crypto/async_tx/Makefile

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/async_tx/Makefile`
- Purpose: build map for the async_tx core and optional memcpy/xor/PQ/RAID6 components.
- Important structure: `async_tx.o` is the core; higher-level helpers (`async_memcpy.o`, `async_xor.o`, `async_pq.o`, `async_raid6_recov.o`) are individually gated; `raid6test.o` is optional under `CONFIG_ASYNC_RAID6_TEST`.
- Dependencies/integration: directly mirrors the Kconfig capability split.
- Risks: none in the make logic itself.
- Study notes: useful for mapping which source files are required for each async offload feature set.
