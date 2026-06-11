# Research: sources/bpf-next/arch/mips/pic32/common/reset.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pic32/common/reset.c`
Purpose: PIC32 restart/halt implementation. Key symbols: `pic32_halt()`, `pic32_machine_restart()`, `pic32_machine_halt()`, and `mips_reboot_setup()`. Dependencies: PIC32 reset base/platform data, `pic32_syskey_unlock()`, reboot hooks `_machine_restart/_machine_halt`, and `pm_power_off`. Integration role: restart writes software reset register after SYSKEY unlock; halt loops in `wait`. Risks/study notes: `pic32_machine_restart()` leaks the temporary `ioremap()` and relies on magic write/read sequencing.
