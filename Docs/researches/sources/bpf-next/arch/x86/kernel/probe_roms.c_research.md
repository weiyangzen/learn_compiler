# Research: sources/bpf-next/arch/x86/kernel/probe_roms.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/probe_roms.c`
- Purpose: discovers BIOS/system/video/adapter ROM regions, registers them as resources, and exposes mapping helpers for PCI option ROM access.
- Important symbols/config: static resources `system_rom_resource`, `extension_rom_resource`, `adapter_rom_resources[]`, `video_rom_resource`; helpers `find_oprom()`, `pci_map_biosrom()`, `pci_biosrom_size()`, `probe_roms()`.
- Dependencies/integration: parses ROM signatures/checksums directly from ISA memory space (`isa_bus_to_virt`), uses PCI driver ID tables for option ROM matching, and registers regions in `iomem_resource`.
- Risks: legacy memory probing is fault-prone, hence extensive `get_kernel_nofault` use. Matching assumes ROM PCI data structures are readable and minimally sane.
- Study notes: the ROM scan order matters: video ROM, system ROM, extension ROM, then adapter ROMs on 2 KiB boundaries.
