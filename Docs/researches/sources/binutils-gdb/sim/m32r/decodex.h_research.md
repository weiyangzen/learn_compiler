# Research: sources/binutils-gdb/sim/m32r/decodex.h

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/decodex.h`
Purpose: generated public decode header for the `m32rxf` core. It exposes decoder/init entry points and the enums that define instruction IDs and semantic format IDs.

Important symbols/configuration: `M32RXF_INSN_TYPE` enumerates both real instructions and simulator-only pseudo-instructions (`X_*`, `PAR_*`, `WRITE_*`); `M32RXF_SFMT_TYPE` enumerates argument layouts used by semantic handlers. Declares `m32rxf_decode`, `m32rxf_init_idesc_table`, and semantic-table initializers.

Dependencies: depends on shared simulator types like `SIM_CPU`, `IDESC`, `ARGBUF`, `CGEN_INSN_WORD`. Declares model callback signatures such as `m32rxf_model_m32rx_u_store/load/cti/mac/cmp/exec`, which connect decode/timing metadata to the profiling model.

Integration role: this is the type contract tying together generated decode, generated semantics/model code, and handwritten simulator support. Other m32rx files use its enums to index descriptor tables and reason about parallel/writeback variants.

Risks: enum ordering is ABI-like inside the simulator because tables index by these values; regenerated output must stay consistent with generated `semx-switch.c`/`modelx.c`. The long enum includes pseudo-instruction IDs intermixed with real opcodes, so code must not assume dense “real ISA only” ranges.

Study notes: the key thing to notice is that m32rx parallel execution is represented explicitly in the instruction enum, not as a runtime flag layered onto one opcode.
