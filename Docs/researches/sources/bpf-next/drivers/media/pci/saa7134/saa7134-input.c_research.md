# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-input.c

Source group: `group-002172-c2650d4de884`
Grouped report: `Docs/researches/groups/group-002172-c2650d4de884_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-input.c`
- Purpose: infrared remote support for both GPIO-based and I2C-based remotes, wired into rc-core and the main IRQ path.
- Important symbols/config: module params `disable_ir`, `ir_debug`, `pinnacle_remote`; GPIO decoder `build_key()`, many board-specific `get_key_*` helpers, `saa7134_ir_open/close`, `saa7134_input_init1()`, and `saa7134_probe_i2c_ir()`.
- Dependencies: rc-core, timer/IRQ infrastructure, SAA7134 GPIO registers, the I2C adapter for external IR microcontrollers, and board tables for remote type and keymap selection.
- Integration role: GPIO remotes are configured in `saa7134_input_init1()` during core init; I2C remotes are probed after bus registration; runtime delivery enters through `saa7134_input_irq()` from the core IRQ handler or timer polling.
- Risks: behavior is highly board-specific and timing-sensitive; some remotes use polling, some edge IRQs, some raw IR edge capture; several paths rely on GPIO side effects during open/resume to receive key-up events.
- Study notes: separate the three modes mentally: GPIO scancode extraction, raw edge capture (`raw_decode`), and I2C helper remotes; the board switch in `saa7134_input_init1()` is the policy center.
