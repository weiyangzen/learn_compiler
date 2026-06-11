# Research: sources/bpf-next/arch/arm/mach-mvebu/pm.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/pm.c`
Purpose: generic MVEBU suspend support, including suspend-to-RAM for supported Armada SoCs. Important symbols: `mvebu_pm_powerdown()`, boot-info protocol constants (`BOOT_INFO_ADDR`, `BOOT_MAGIC_WORD`), `mvebu_pm_store_armadaxp_bootinfo()`, `mvebu_enter_suspend()`, `mvebu_pm_ops`, `mvebu_pm_suspend_init()`. Dependencies: CPU PM, outer cache, ARM suspend framework, MBUS save helper, board callback from `pm-board.c`, DT SDRAM controller node. Integration role: flushes caches, programs SDRAM self-refresh, stores resume script for bootloader consumption, enters `cpu_suspend()`, then restores coherency on resume. Risks/study notes: heavily hardcodes bootloader ABI and register addresses; supported `PM_SUSPEND_MEM` depends on `mvebu_board_pm_enter != NULL`, and resource mappings acquired in init are never released.
