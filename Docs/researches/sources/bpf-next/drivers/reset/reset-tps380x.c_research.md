# Research: sources/bpf-next/drivers/reset/reset-tps380x.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-tps380x.c`
- Purpose: GPIO-backed reset controller for TI TPS3801 voltage supervisor/reset chips, modeling the chip as a single reset line with required reset pulse duration.
- Key symbols: `tps380x_reset_assert()` drives reset GPIO high; `deassert()` drives low then sleeps `reset_ms`; per-compatible timing data is provided via `tps380x_reset_devdata`.
- Dependencies/integration: requires `"reset"` GPIO from firmware and zero-cell OF reset spec; only `ti,tps3801` is supported in current match table.
- Risks/study notes: driver uses `max_reset_ms` unconditionally rather than typ/min; there is no status op and no multi-line support, so it is intentionally minimal.
