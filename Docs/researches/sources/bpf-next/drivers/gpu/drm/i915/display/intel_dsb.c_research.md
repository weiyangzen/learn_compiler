# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsb.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsb.c`
Implements Display State Buffer command construction, submission, chaining, waits, polling, GOSUB, IRQ handling, and buffer management indirection through `display->parent->dsb`. Important pieces are the in-memory instruction encoder (`intel_dsb_emit`, indexed/direct writes, wait opcodes), timing helpers for VRR/vblank/PSR-safe windows, alignment/cacheline rules, `intel_dsb_prepare()/commit()/wait()`, and error interrupt handling. This is a central batching/offload path for display register programming on Gen12+; risks are high because correctness depends on exact hardware alignment, scanline math, workarounds (`Wa_16024917128`), busy-state handling, and the fact that DSB can only write registers, never read.
