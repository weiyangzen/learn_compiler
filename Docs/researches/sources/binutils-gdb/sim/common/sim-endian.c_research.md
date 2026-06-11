# Research: sources/binutils-gdb/sim/common/sim-endian.c

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-endian.c`
- Purpose: implementation of host/target/big/little-endian conversion helpers and subword split/join logic.
- Important symbols: `_SWAP_{1,2,4,8,16}` backends, generated endian helpers via `sim-n-endian.h`, plus `sim_endian_split_16` and `sim_endian_join_16`.
- Dependencies/integration: relies on `HOST_BYTE_ORDER`, target byte-order config, and simulator fixed-width types.
- Risks: conversion paths assume conventional host networking helpers when available, else fall back to manual swapping; correctness of the 128-bit-like `unsigned_16` handling depends on the simulator’s custom type layout.
- Study notes: the repeated `sim-n-endian.h` inclusion is where most size-specific conversion functions actually come from.
