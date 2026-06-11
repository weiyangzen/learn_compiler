# Research: sources/bpf-next/drivers/block/null_blk/null_blk.h

Source group: `group-001066-bb99fcfbb4a4`
Grouped report: `Docs/researches/groups/group-001066-bb99fcfbb4a4_research.md`

## `sources/bpf-next/drivers/block/null_blk/null_blk.h`
- Purpose: shared types and declarations for the null block driver, including per-command, per-queue, per-device, and per-instance state plus zoned helper declarations.
- Important symbols/configuration: `struct nullb_cmd` carries completion status, timeout mode, queue pointer, and timer; `struct nullb_queue` holds poll/requeue state; `struct nullb_device` stores configfs state, backend configuration, cache/data radix trees, badblocks, zoned metadata, queue counts, and feature toggles; `struct nullb` is the live disk instance with tag set, queue pointer, timers, and locks.
- Dependencies: blk-mq, configfs, hrtimer, badblocks, optional zoned build paths.
- Integration role: ties `main.c`, `trace.h`, and optional zoned code together. The public helper prototypes show which parts of request processing can be delegated to zoned code or shared helpers.
- ABI/binary-tooling relevance: mostly internal kernel structs, but layout stability matters for tracepoint field access and the split between persistent config (`nullb_device`) and active runtime instance (`nullb`).
- Risks: `nullb_device` mixes immutable-ish config with mutable runtime counters and feature bits; zoned support is conditionally stubbed, so callers must tolerate `-ENODEV`/`-EOPNOTSUPP` on non-zoned builds.
- Study notes: this header is the map for `main.c`; the distinction between `nullb_device` and `nullb` is especially important.
