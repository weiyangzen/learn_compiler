# Research: sources/bpf-next/drivers/ata/pata_of_platform.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_of_platform.c`
Thin OF wrapper around the generic platform PATA helper `__pata_platform_probe()`. It translates DT resources/properties into generic probe parameters: address resources 0/1 for CMD/CTL, optional IRQ, `reg-shift`, `pio-mode`, and `ata-generic,use16bit`, then computes a descending `pio_mask` from the requested max mode. Dependencies are OF address helpers, platform device APIs, `linux/ata_platform.h`, and libata; integration is a `platform_driver` for `compatible = "ata-generic"`. Risks/study notes: validation is minimal, no controller-specific tuning exists here, and wrong DT `pio-mode`/address layout directly misconfigures the generic backend.
