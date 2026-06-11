# Research: sources/bpf-next/arch/arm/mach-mvebu/pm-board.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/pm-board.c`
Purpose: board-specific suspend handshake for Armada XP GP boards using a PM PIC over GPIOs. Important symbols: `mvebu_armada_pm_enter()`, `pic_gpios[]`, `pic_raw_gpios[]`, `gpio_ctrl`, `mvebu_armada_pm_init()` (`device_initcall_sync`). Dependencies: OF GPIO parsing, GPIO descriptor API, MMIO on the GPIO controller, generic MVEBU suspend registration `mvebu_pm_suspend_init()`. Integration role: installs the board callback used by generic suspend-to-RAM code to enter self-refresh and send out-of-band GPIO commands. Risks/study notes: very timing-sensitive path (`mdelay(3000)`, inline assembly loop); assumes exact three-GPIO protocol and manually reconstructs raw GPIO bits from DT phandles.
