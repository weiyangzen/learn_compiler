# Research: sources/bpf-next/arch/parisc/include/uapi/asm/pdc.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/pdc.h`
Purpose: large UAPI surface for PA-RISC firmware/PDC interfaces and firmware-described data structures.

Important symbols/configuration:
- Enumerates PDC return codes and major call numbers/options (`PDC_MODEL`, `PDC_CACHE`, `PDC_MEM`, `PDC_PCI_*`, etc.).
- Defines firmware/device-path structs (`hardware_path`, `pdc_module_path`, `pz_device`, `zeropage`).
- Defines firmware result/config structs: cache/TLB info, IODC, BTLB, memory tables, system map, reloc, TOD, PIM/TOC, firm-test blocks.
- Includes CPU ID constants and page-zero offsets.

Dependencies/integration:
- Central contract between kernel and PA-RISC firmware.
- Consumed by platform init, cache discovery, device inventory, QEMU firmware dumping, and exception handling.

Risks/study notes:
- This is highly ABI-sensitive and mixes 32/64-bit structures.
- Several structs rely on bitfields and alignment attributes; compiler layout matters.
- Comments explicitly mention hversion-dependent or incomplete behavior in places.
