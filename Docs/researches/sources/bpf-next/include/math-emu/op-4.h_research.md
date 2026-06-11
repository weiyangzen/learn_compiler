# Research: sources/bpf-next/include/math-emu/op-4.h

Source group: `group-003825-38f827e063e7`
Grouped report: `Docs/researches/groups/group-003825-38f827e063e7_research.md`

## `sources/bpf-next/include/math-emu/op-4.h`
- Purpose: four-word fraction backend for higher-precision soft-float formats.
- Important symbols/config:
  Four-limb storage `X##_f[4]`; multiword shifts with sticky-bit preservation; compare/zero/overflow predicates.
  Raw pack/unpack helpers `_FP_UNPACK_RAW_4*`, `_FP_PACK_RAW_4*`.
  Large multiplication/division/square-root kernels and fallback add/sub/dec helpers (`__FP_FRAC_ADD_3/4`, `__FP_FRAC_SUB_3/4`, etc.).
  Width-conversion and integer assembly/disassembly macros.
- Dependencies: generic math-emu types/macros plus `op-8.h` for temporary 8-word products in multiplication.
- Integration role: supports emulated formats wider than two words and acts as the bridge to even larger temporaries during intermediate arithmetic.
- Risks:
  Very macro-dense and algorithmically intricate; easy place for carry/borrow or shift bugs.
  Comments already note prior breakage (“This one was broken too”), which is a maintenance signal.
  Some conversion macros are described by the authors as potentially dubious.
- Study notes: this file is more than storage helpers; it embeds full multi-limb arithmetic recipes. The explicit self-doubt in comments is worth remembering when tracing precision bugs.
