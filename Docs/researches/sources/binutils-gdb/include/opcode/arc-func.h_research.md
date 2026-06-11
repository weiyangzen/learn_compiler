# Research: sources/binutils-gdb/include/opcode/arc-func.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/opcode/arc-func.h`
- Purpose: collection of small static replace helpers that patch ARC relocation/immediate bitfields into instruction words.
- Important symbols/config: each `replace_*` function clears a mask and inserts selected bits from `value` into `insn`; examples include generic widths (`replace_bits8/16/24/word32`), endianness-specific `replace_bits24_be`, long immediates, and split displacement encodings like `replace_disp21h`, `replace_disp25w`, `replace_disp12s`.
- Dependencies/integration: guarded with `#ifndef REPLACE_*` so the header can be safely included multiple times or selectively overridden; functions are `ATTRIBUTE_UNUSED static`, implying inclusion into compilation units that need inline-ish helpers.
- Risks: these helpers trust callers to pre-scale/sign-adjust values correctly; naming conventions (`h`, `w`, `s`, `ls`) encode format knowledge that is not self-validating.
- Study notes: best read alongside the ARC relocation descriptions that consume them. Each function is effectively an executable bitfield diagram.
