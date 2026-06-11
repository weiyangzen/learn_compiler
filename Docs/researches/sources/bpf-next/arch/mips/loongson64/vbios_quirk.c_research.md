# Research: sources/bpf-next/arch/mips/loongson64/vbios_quirk.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/vbios_quirk.c`
Purpose: PCI fixup for shadowed ATI VGA ROMs provided by firmware. `pci_fixup_video()` rewrites `PCI_ROM_RESOURCE` from `loongson_sysconf.vgabios_addr` when the device ROM BAR is empty, then declares a class-header fixup for ATI VGA device `0x9615`. Integration role is PCI resource correction for firmware-provided VBIOS.
