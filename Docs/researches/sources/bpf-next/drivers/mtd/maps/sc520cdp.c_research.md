# Research: sources/bpf-next/drivers/mtd/maps/sc520cdp.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/sc520cdp.c`
- Purpose: map driver for AMD SC520 CDP flash banks; probes two 32-bit ROM banks and one 8-bit DIL flash, and concatenates the first two into one virtual MTD when present.
- Key symbols/config: `REPROGRAM_PAR` is enabled by default and rewrites MMCR PAR registers so the flashes appear at saner physical addresses; `sc520cdp_map[]` describes the three windows; probing falls back through `"cfi_probe"`, `"jedec_probe"`, then `"map_rom"`.
- Dependencies/integration/risk: depends on SC520 MMCR/PAR layout knowledge, raw `ioremap()` access, and `mtd_concat_create()`. Main risk is discovery/concatenation fragility: `devices_found >= 2` triggers concatenation of `mymtd[0]` and `mymtd[1]` specifically, even if the two found devices were not those slots.
