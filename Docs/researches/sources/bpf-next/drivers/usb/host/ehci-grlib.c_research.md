# Research: sources/bpf-next/drivers/usb/host/ehci-grlib.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-grlib.c`
- Purpose: EHCI platform driver for Aeroflex Gaisler GRLIB/GRUSBHC controllers on LEON/GRLIB systems.
- Important symbols/config: static `ehci_grlib_hc_driver`, known capability version `GRUSBHC_HCIVERSION`, and probe logic that detects endianness by reading `hc_capbase`.
- Dependencies/integration: uses OF resource/IRQ parsing, generic EHCI callbacks directly in a locally defined `hc_driver`, and registers `ehci_grlib_driver` matched by OF names `GAISLER_EHCI` / `01_026`.
- Risks: endianness detection is heuristic based on the capability version constant; IRQ mapping disposal is manual.
- Study notes: unlike most other platform files here, it does not use `ehci_init_driver()` overrides and instead defines a full `hc_driver` table.
