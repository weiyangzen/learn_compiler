# Research: sources/bpf-next/arch/sh/lib/ashiftrt.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/lib/ashiftrt.S`
- Purpose: fixed-count arithmetic right-shift helper entry table for `r4`.
- Important symbols: exports `__ashiftrt_r4_0` through `_32`, with fall-through instruction sharing.
- Dependencies/integration: compiler/libgcc-style helper used by generated code on SH.
- Risks/study notes: label chaining is dense but intentional; `_31/_32` use `rotcl/subc` to synthesize full-sign-fill results.
