# Research: sources/bpf-next/drivers/gpio/gpio-sch311x.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-sch311x.c`
- Purpose: GPIO driver for SMSC SCH311x Super-I/O chips, discovered by probing fixed Super-I/O config ports and then exposing six 8-bit GPIO blocks.
- Important symbols/config: Super-I/O enter/exit keys, `sch311x_detect()`, per-block tables `sch311x_gpio_blocks[]`, block config bits `DIR/INVERT/OPEN_DRAIN`.
- Dependencies/integration: global module init scans `0x2e/0x4e/0x162e/0x164e`, creates a singleton platform device with runtime register base as platform data, then platform probe registers six gpiochips.
- Risks: some lines are absent (`config_regs[offset] == 0`) and only fail at request time; detection and device creation are module-global, not hotplug-oriented; no IRQ support exists.
- Study notes: per-pin configuration registers are separately requested/released as I/O regions; `set_config()` only handles open-drain vs push-pull.
