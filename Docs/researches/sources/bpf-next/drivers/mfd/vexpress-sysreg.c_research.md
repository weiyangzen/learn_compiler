# Research: sources/bpf-next/drivers/mfd/vexpress-sysreg.c

Source group: `group-002297-196fcff7733e`
Grouped report: `Docs/researches/groups/group-002297-196fcff7733e_research.md`

## `sources/bpf-next/drivers/mfd/vexpress-sysreg.c`
Purpose: MFD wrapper for Versatile Express system registers, splitting a miscellaneous MMIO sysreg block into smaller GPIO-style child devices plus a syscfg device.

Important symbols/configuration:
- Register offsets define the sysreg layout (`SYS_LED`, `SYS_MCI`, `SYS_FLASH`, `SYS_MISC`, etc.).
- Software nodes and property tables assign labels and `ngpios` metadata to three `basic-mmio-gpio` child cells.
- `vexpress_sysreg_cells[]` maps:
  - `SYS_LED` to an 8-GPIO child,
  - `SYS_MCI` to a 2-GPIO child,
  - `SYS_FLASH` to a 1-GPIO child,
  - `SYS_MISC..+0x4c` to `vexpress-syscfg`.
- `vexpress_sysreg_probe()` also creates a duplicate in-driver `gpio_generic_chip` for `SYS_MCI` “for compatibility with older trees”.

Dependencies and integration role:
- Depends on MMIO mapping, gpiolib generic MMIO helpers, OF platform matching, software nodes/property entries, and MFD core.
- Acts as a simple partitioning layer over a monolithic register block so generic child drivers can bind to subsets.

Risks:
- The duplicate `SYS_MCI` exposure means two Linux GPIO interfaces can target the same register region; this is deliberate for compatibility but easy to misread.
- `devm_ioremap()` is used directly from the MEM resource start/size; there is no `devm_platform_ioremap_resource()` style validation wrapper here.
- Static `mfd_cell` resource initializers bake offsets and sizes into the driver; portability depends entirely on the shared sysreg layout.

Study notes:
- This is a compact example of using software nodes to retrofit child-device properties without DT subnodes.
- The file does almost no policy beyond carving resources and delegating to generic helpers.
