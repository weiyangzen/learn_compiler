# Research: sources/bpf-next/arch/sh/include/mach-kfr2r09/mach/kfr2r09.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-kfr2r09/mach/kfr2r09.h`
KFR2R09 LCD hookup contract. When `CONFIG_FB_SH_MOBILE_LCDC` is enabled it exposes `kfr2r09_lcd_setup()`/`kfr2r09_lcd_start()` using `sh_mobile_lcdc_sys_bus_ops`; otherwise it provides stubs returning `-ENODEV` or no-op, so build config directly changes caller behavior.
