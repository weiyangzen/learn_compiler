# Research: sources/bpf-next/arch/arm/mach-mvebu/mvebu-soc-id.h

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/mvebu-soc-id.h`
Purpose: public MVEBU SoC ID/revision constants plus accessor prototype. Important symbols: Armada XP/370/375/38x device IDs and revisions, `mvebu_get_soc_id()`, and a stub returning `-1` when `CONFIG_ARCH_MVEBU` is off. Integration role: shared compile-time identification table for workarounds and platform logic. Risks/study notes: names include minor typos (`Amada`) but semantics are clear; this is not an exhaustive SoC catalog.
