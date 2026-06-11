# Research: sources/bpf-next/drivers/mtd/maps/solutionengine.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/solutionengine.c`
- Purpose: very small board map driver for Hitachi Solution Engine-style systems; probes flash and EPROM at two possible fixed locations and swaps addresses if needed.
- Key symbols/config: `soleng_flash_map` and `soleng_eprom_map` are fixed 4 MiB, 32-bit maps using SH `P1SEGADDR`/`P2SEGADDR`; flash uses `"cfi_probe"`, EPROM uses `"map_rom"`; flash partitions come from `"RedBoot"` or `"cmdlinepart"`.
- Dependencies/integration/risk: depends on architecture direct-mapped segments instead of `ioremap()`, and on MTD probe/register helpers. Study note: there is no dynamic resource discovery or reservation; the entire driver is a board-layout assumption wrapper.
