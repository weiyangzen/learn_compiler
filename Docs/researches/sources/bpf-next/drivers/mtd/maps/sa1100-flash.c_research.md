# Research: sources/bpf-next/drivers/mtd/maps/sa1100-flash.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/sa1100-flash.c`
- Purpose: platform MTD map driver for SA11x0 boards; it discovers one or more flash resources from a `platform_device`, probes each bank, optionally concatenates them, and registers partitions via `"cmdlinepart"`/`"RedBoot"`.
- Key symbols/config: `sa_subdev_info` and `sa_info` track per-bank `map_info`/`mtd_info`; `sa1100_set_vpp()` reference-counts VPP toggling under `sa1100_vpp_lock`; `sa1100_probe_subdev()` derives `bankwidth` from `MSC0` for `SA1100_CS0_PHYS`/`SA1100_CS1_PHYS`; `sa1100_setup_mtd()` uses `kzalloc_flex()` and `mtd_concat_create()`.
- Dependencies/integration/risk: depends on ARM SA1100 platform data (`struct flash_platform_data`, `set_vpp`, `init`, `exit`) plus generic MTD map/concat APIs; integrates as `platform_driver` `"sa1100-mtd"`. Risk areas are board-specific bankwidth assumptions, global VPP refcount across all subdevices, and `sa1100_mtd_probe()` ignoring the return value of `mtd_device_parse_register()`.
