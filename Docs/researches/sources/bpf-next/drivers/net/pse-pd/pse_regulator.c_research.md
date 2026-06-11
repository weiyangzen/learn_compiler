# Research: sources/bpf-next/drivers/net/pse-pd/pse_regulator.c

Source group: `group-002704-b749fba95177`
Grouped report: `Docs/researches/groups/group-002704-b749fba95177_research.md`

## `sources/bpf-next/drivers/net/pse-pd/pse_regulator.c`
- Purpose: Minimal PSE controller driver that wraps a single regulator as a PoDL PSE without auto-classification.
- Important symbols/configuration: `struct pse_reg_priv`, controller ops `pse_reg_ops`, and `pse_reg_probe` which acquires a `"pse"` regulator and registers a `pse_controller_dev` with `ETHTOOL_PSE_PODL`.
- Dependencies: Platform driver model, OF matching (`"podl-pse-regulator"`), regulator consumer APIs, and the shared PSE core.
- Integration role: Acts as the simplest backend for the framework: one logical PSE line whose enabled state directly mirrors a regulator.
- Risks/study notes: There is no IRQ/event logic, no power budgeting, and no power measurement. Admin state is cached in software and power status is derived from `regulator_is_enabled()`, so this is a straightforward reference implementation for the framework API surface.
