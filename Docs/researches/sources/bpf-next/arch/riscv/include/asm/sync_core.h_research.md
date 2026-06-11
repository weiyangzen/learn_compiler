# Research: sources/bpf-next/arch/riscv/include/asm/sync_core.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/sync_core.h`
Core-serialization helpers for user return and cross-CPU icache sync requests. `sync_core_before_usermode()` emits `fence.i`, and SMP `prepare_sync_core_cmd()` marks an `mm`’s `icache_stale_mask`. Integration role is executable memory coherency; study note is that xRET is explicitly treated as non-serializing on RISC-V.
