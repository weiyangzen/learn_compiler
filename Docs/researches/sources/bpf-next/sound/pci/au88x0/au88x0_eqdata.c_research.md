# Research: sources/bpf-next/sound/pci/au88x0/au88x0_eqdata.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_eqdata.c`
Purpose: Constant coefficient, gain, state, and level tables for EQ reset, passthrough, and “normal” 10-band operation.

Important symbols/configuration: `asEqCoefsZeros`, `asEqCoefsPipes`, `asEqCoefsNormal`, `eq_gains_normal`, `eq_gains_zero`, `eq_gains_current`, `eq_states_zero`, `asEqOutStateZeros`, `eq_levels`.

Dependencies: textually included into `au88x0_eq.c`.

Integration role: supplies canned hardware programming data for zero state, bypass pipe, and default EQ profile.

Risks: `asEqCoefsPipes` length differs from the 50-coefficient normal layout, so callers depend on only the leading subset. Data provenance is partly external (“win2k inf file”).

Study notes: `asEqCoefsNormal` is the only full, named working coefficient set in view; everything else is reset or passthrough scaffolding.
