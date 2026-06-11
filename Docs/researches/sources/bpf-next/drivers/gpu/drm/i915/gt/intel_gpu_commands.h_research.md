# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gpu_commands.h

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gpu_commands.h`
- Purpose: shared command encoding header for Intel GPU instructions, especially MI/3D/media/GSC commands and bitfield helpers used by emitters and command parser logic.
- Important symbols/configuration: alignment constants, generic instruction-field macros (`INSTR_CLIENT_SHIFT`, `MI_INSTR`, `GFX_INSTR`, `MEDIA_INSTR`, `GSC_INSTR`), a very large set of concrete command encodings (`MI_BATCH_BUFFER_START`, `MI_LOAD_REGISTER_IMM`, `PIPE_CONTROL_*`, `MI_UPDATE_GTT`, `GSC_FW_LOAD`, etc.), and helpers like `gen8_canonical_addr()` and `__gen6_emit_bb_start()`.
- Dependencies: only `<linux/bitops.h>` plus kernel bitfield macros already in scope from other includes.
- Integration role: this is low-level ABI/binary-tooling material. Engine emit code relies on these exact encodings when building ring commands, and parser code uses opcode/length helpers such as `MI_OPCODE`, `IS_MI_LRI_CMD`, and `MI_LRI_LEN`.
- Risks: this header encodes hardware packet formats directly; wrong bits mean GPU faults or silent corruption. Several macros are generation-specific or overloaded by platform, so callers must gate usage carefully.
- Study notes: best read by command family: MI, 3D/BLT, media, parser-only commands, then address helpers. It is a reference table more than executable logic.
