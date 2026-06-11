# Research: sources/bpf-next/arch/x86/math-emu/wm_shrx.S

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/wm_shrx.S`
Purpose: 64-bit right-shift helpers with and without sticky-bit style reporting. Important symbols: `FPU_shrx()` and `FPU_shrxs()`; the latter returns an `eax` flag indicating whether shifted-out bits beyond the first were non-zero. Dependencies/integration: `FPU_round_to_int()` uses `FPU_shrxs()` for integer conversion; other code can use `FPU_shrx()` when only extension bits are needed. Risks: return-value semantics are intentionally non-obvious in `FPU_shrxs()` and pack extra information into low bits of `eax`; callers must match that contract exactly.
