# Research: sources/bpf-next/drivers/media/common/b2c2/flexcop.h

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/flexcop.h`
- Purpose: private umbrella header for FlexCop chip sources, mainly defining debug/logging wrappers on top of `flexcop-common.h`.
- Important symbols: `b2c2_flexcop_debug` extern and `deb_*` macros (`deb_info`, `deb_i2c`, `deb_ts`, etc.) gated by `CONFIG_DVB_B2C2_FLEXCOP_DEBUG`.
- Dependencies: requires `flexcop-common.h` for core type declarations and probably printk helpers.
- Integration role: included by all FlexCop C files to standardize logging behavior and shared private declarations.
- Risks: debug macros compile to `no_printk()` when disabled, so code must not rely on side effects inside logging arguments.
- Study notes: log level bits match the module parameter description in `flexcop.c`.
