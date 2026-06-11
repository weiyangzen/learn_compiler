# Research: sources/bpf-next/arch/m68k/fpsp040/slog2.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/slog2.S`
- Purpose: thin wrappers for `log10` and `log2`, normalized and denormalized.
- Important symbols: `slog10`, `slog10d`, `slog2`, `slog2d`, constants `INV_L10`, `INV_L2`, `invalid`, `continue`.
- Dependencies: external `slogn`, `slognd`, `t_frcinx`, `t_operr`; uses `d1` as saved FPCR.
- Integration role: composition layer on top of natural-log kernels. `slog2` also short-circuits exact powers of two by inspecting exponent/mantissa fields directly.
- Risks: power-of-two fast path depends on exact extended-format layout in memory; negative-input rejection happens before calling `slogn`, so behavior must stay aligned with wrapper assumptions.
- Study notes: this file is intentionally small; most real work is delegated to `slogn`/`slognd`.
