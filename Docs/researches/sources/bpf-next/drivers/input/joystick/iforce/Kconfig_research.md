# Research: sources/bpf-next/drivers/input/joystick/iforce/Kconfig

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/iforce/Kconfig`
- Purpose: Kconfig entries for the I-Force force-feedback joystick/wheel stack.
- Important symbols/config: `JOYSTICK_IFORCE` is the core tristate; `JOYSTICK_IFORCE_USB` and `JOYSTICK_IFORCE_232` gate transport-specific modules on `USB` and `SERIO`.
- Dependencies/integration: core depends on `INPUT && INPUT_JOYSTICK`; subdrivers depend on the core symbol plus transport subsystem support.
- Risks/study notes: help text explicitly requires selecting at least one transport suboption; serial mode references `inputattach`, indicating userspace setup is part of deployment.
