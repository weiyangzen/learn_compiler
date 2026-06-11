# Research: sources/bpf-next/drivers/input/tablet/kbtab.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/tablet/kbtab.c`
- Purpose: simple USB driver for the KB Gear JamStudio tablet.
- Important symbols/config: module parameter `kb_pressure_click` controls whether pressure is reported as `ABS_PRESSURE` (`-1`) or converted into `BTN_LEFT`; `kbtab_irq()` decodes fixed 8-byte packets into X/Y, right button, and pressure/click.
- Dependencies/integration: one interrupt-IN endpoint, coherent buffer, `input_register_device`, one USB device ID.
- Risks/study notes: the driver always reports `BTN_TOOL_PEN = 1`, so proximity/lift is not modeled; left-click behavior is compile/runtime policy rather than raw hardware reporting; packet format handling is minimal.
