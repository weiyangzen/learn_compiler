# Research: sources/bpf-next/drivers/opp/Kconfig

Source group: `group-002941-230897087934`
Grouped report: `Docs/researches/groups/group-002941-230897087934_research.md`

## `sources/bpf-next/drivers/opp/Kconfig`
Purpose: declares the core `PM_OPP` Kconfig symbol for the Operating Performance Points framework.

Important symbols/configuration:
- `config PM_OPP` is a `bool`; no prompt is shown here, so it is selected elsewhere.
- Help text defines OPPs as frequency/voltage tuples per voltage domain and points readers to `Documentation/power/opp.rst`.

Dependencies:
- None expressed directly in this fragment; downstream symbols and code gate optional OF/debugfs/TI support.

Integration role:
- Serves as the umbrella config enabling the OPP core under `drivers/opp/`.

Risks:
- Since it is non-prompted here, enablement path must be understood from parent Kconfig/select users, not this file alone.

Study notes:
- Treat this as the anchor symbol for the whole OPP subsystem; the real feature matrix is in the `Makefile` and source `#ifdef`s.
