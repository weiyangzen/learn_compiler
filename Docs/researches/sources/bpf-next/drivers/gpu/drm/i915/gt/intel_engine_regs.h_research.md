# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_regs.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_regs.h`
- Purpose: register-definition header for engine/ring MMIO blocks and many bitfields across generations.
- Important symbols: ring registers (`RING_HEAD/TAIL/CTL/MI_MODE/...`), execution list registers, PDP/context-control registers, predicate registers, force-to-nonpriv slots, power/clock state bits, and many per-register field masks.
- Dependencies: only `i915_reg_defs.h`.
- Integration role: shared ABI-like source of truth for MMIO offsets and bit encodings used throughout engine command, init, dump, reset, and PM code.
- Risks: hardware-facing constants are brittle; incorrect field use can cause subtle engine breakage. Some names overlap by generation or engine class, so call-site context matters.
- Study notes: indispensable reference when tracing `ENGINE_READ/WRITE()` usage in engine and command-emission files.
