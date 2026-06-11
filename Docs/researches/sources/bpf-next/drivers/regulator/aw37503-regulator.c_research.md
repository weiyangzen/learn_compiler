# Research: sources/bpf-next/drivers/regulator/aw37503-regulator.c

Source group: `group-003121-a77d3643cfbe`
Grouped report: `Docs/researches/groups/group-003121-a77d3643cfbe_research.md`

## `sources/bpf-next/drivers/regulator/aw37503-regulator.c`
- Simple two-output I2C regulator driver for the AW37503, exposing positive and negative outputs (`VPOS`, `VNEG`) with programmable voltage and optional active discharge.
- Important pieces are `struct aw37503_regulator`, per-rail GPIO parse callback `aw37503_of_parse_cb()`, the descriptor macro `AW37503_REGULATOR_DESC`, and a narrow regmap window that explicitly excludes nonexistent addresses.
- Dependencies: I2C, regmap, regulator core, GPIO consumer API, and OF matching.
- Integration role: voltage selection is register-backed, but enable/disable is handled through optional per-regulator enable GPIOs rather than hardware enable bits. Active-discharge control is mapped to bits in `AW37503_REG_APPS`.
- Risks/quirks: if no enable GPIO exists, `is_enabled()` always reports true and enable/disable become effectively GPIO-only no-ops; the driver tracks GPIO state in software rather than reading back a hardware enable state; probe registers both rails unconditionally.
- Study notes: good example of a hybrid regulator implementation where voltage lives in PMIC registers but power gating is board-specific GPIO wiring.
