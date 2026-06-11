# Research: sources/bpf-next/arch/riscv/lib/tishift.S

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/tishift.S`
- Purpose and integration: 128-bit shift helper routines `__lshrti3`, `__ashrti3`, and `__ashlti3` for 64-bit builds needing compiler runtime support.
- Key symbols/config/deps/risks: these routines treat `(a1:a0)` as a two-word integer and special-case shifts crossing the 64-bit midpoint. Study sign-extension behavior in `__ashrti3` and the word-split ABI if tracing compiler-generated callers.
