# Research: sources/bpf-next/include/vdso/align.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/align.h`
Purpose: lightweight alignment helpers for vDSO code. It wraps constant/alignment macros from `vdso/const.h`; risk is the usual power-of-two requirement for `ALIGN*` and type-preserving pointer casts via `typeof`.
