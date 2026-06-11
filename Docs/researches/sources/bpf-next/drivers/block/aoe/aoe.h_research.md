# Research: sources/bpf-next/drivers/block/aoe/aoe.h

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/aoe/aoe.h`
Purpose: shared ABI and internal structure header for the AoE driver.

Important symbols/configuration: protocol constants (`AOECMD_*`, flags, `AOE_HVER`), on-wire headers `aoe_hdr`, `aoe_atahdr`, `aoe_cfghdr`, device/target/frame/buffer state structs, `DEVFL_*` state bits, queueing/timing constants, and cross-file function declarations.

Dependencies/integration: included by all AoE source files; exposes Linux block/network types and the internal driver object graph (`aoedev` -> `aoetgt` -> `frame`/interfaces).

Risks: shared state is flag-heavy and concurrency-sensitive; structure layout changes affect all submodules and, for wire headers, protocol compatibility.

Study notes: `frame.tag` and the `factive`/`rexmitq` design are central to understanding AoE request lifecycle.
