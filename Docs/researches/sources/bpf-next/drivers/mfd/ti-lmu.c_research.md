# Research: sources/bpf-next/drivers/mfd/ti-lmu.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/ti-lmu.c`
**Purpose:** TI Lighting Management Unit core that powers up chips, builds a simple regmap, initializes a notifier head, and registers device-specific regulator/backlight/LED/fault-monitor children. **Key symbols:** `struct ti_lmu_data`, `ti_lmu_enable_hw()`, per-chip `mfd_cell` arrays via `TI_LMU_DATA()`, OF/I2C ID tables. **Dependencies/integration:** optional `enable` GPIO gates hardware power; LM3631 has an extra `LCD_EN` software step; children use shared `struct ti_lmu`. **Risks/study notes:** functionality is highly SKU-driven, with `max_register` and child composition coming entirely from match data; notifier setup suggests children may need to recover after hardware fault events.
