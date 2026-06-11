# Research: sources/bpf-next/arch/arm/mach-omap2/omap3-restart.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap3-restart.c`
- Purpose: OMAP3 restart hook.
- Important symbols: `omap3xxx_restart()`.
- Dependencies: `omap3_ctrl_write_boot_mode()` and `omap_prm_reset_system()`.
- Integration role: stores first byte of reboot command into scratchpad boot mode before issuing reset.
- Risks/study notes: only first command byte is preserved; semantics depend on bootloader/ROM behavior that the comment says is uncertain elsewhere.
