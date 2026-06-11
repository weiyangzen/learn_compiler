# Research: sources/bpf-next/include/linux/pinctrl/devinfo.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/pinctrl/devinfo.h`
- Purpose: per-device pinctrl bookkeeping embedded into the device core.
- Important symbols/config: `struct dev_pin_info` containing cached pinctrl handle and standard states; `pinctrl_init_done()` and `dev_pinctrl()`.
- Dependencies/integration: used by the device core to remember pinctrl state associations for each device when `CONFIG_PINCTRL` is enabled.
- Risks/study notes: very small but important layering header; it exposes how standard state caching is attached to `struct device` via `dev->pins`.
