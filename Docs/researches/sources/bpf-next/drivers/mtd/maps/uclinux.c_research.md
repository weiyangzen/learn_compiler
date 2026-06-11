# Research: sources/bpf-next/drivers/mtd/maps/uclinux.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/uclinux.c`
- Purpose: generic uClinux memory-mapped ROM/RAM MTD exposing the filesystem image that follows the kernel BSS.
- Key symbols/config: `MAP_NAME` switches between `"rom"` and `"ram"` based on `CONFIG_MTD_ROM`; module param `physaddr` overrides the default start (`__bss_stop`); if size is unset it is parsed from a header word at `phys+8`; `_point` is overridden by `uclinux_point()` for direct mapping.
- Dependencies/integration/risk: depends on NOMMU/direct-mapped memory assumptions, `phys_to_virt()`, and `do_map_probe("map_rom"/"map_ram")`; it registers a single `"ROMfs"` partition. Risk is heavy architecture/layout dependence with minimal validation of the size/header format.
