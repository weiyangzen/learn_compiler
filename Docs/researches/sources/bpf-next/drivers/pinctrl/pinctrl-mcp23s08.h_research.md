# Research: sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08.h

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08.h`
- Purpose: shared declarations for the MCP23x08/17/18 core and its I2C/SPI frontends.
- Important symbols/config: `struct mcp23s08_info` describes frontend-specific regmap/type/label/ngpio/register shift; `struct mcp23s08` holds runtime GPIO, IRQ, regmap, pinctrl, and reset state; exported regmap configs and `mcp23s08_probe_one()`.
- Dependencies/integration: included by the common core plus transport-specific probe files; ties GPIO, IRQ, and pinctrl state together in one object.
- Risks/study notes: `reg_shift` is a compact but critical knob controlling 8-bit vs 16-bit register addressing behavior; callers must keep it aligned with the selected `regmap_config`.
