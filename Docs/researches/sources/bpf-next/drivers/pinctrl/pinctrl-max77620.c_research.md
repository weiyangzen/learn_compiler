# Research: sources/bpf-next/drivers/pinctrl/pinctrl-max77620.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-max77620.c`
- Purpose: MAX77620/MAX20024 PMIC pinctrl driver with mux selection, drive/pull pinconf, and custom FPS (Flexible Power Sequencer) configuration for selected GPIOs.
- Important symbols/config: custom DT pinconf params (`maxim,active-fps-*`, `maxim,suspend-fps-*`), one-pin groups in `max77620_pingroups[]`, per-pin cached state in `pin_info[]` and `fps_config[]`, and mux programming through `MAX77620_REG_AME_GPIO`.
- Dependencies/integration: child platform device under MAX77620 MFD, parent `regmap`, parent firmware node reuse, suspend/resume PM hooks that swap active vs suspend FPS settings on GPIO1-3.
- Risks/study notes: only GPIO1-3 support FPS parameters; suspend FPS writes are staged in memory and applied during suspend, not immediately; the mux path relies on function IDs matching hardware enum values, which works in the visible table ordering but is structurally brittle.
