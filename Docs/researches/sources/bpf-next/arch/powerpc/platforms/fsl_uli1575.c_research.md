# Research: sources/bpf-next/arch/powerpc/platforms/fsl_uli1575.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/fsl_uli1575.c`
Purpose: Freescale-board-specific PCI fixups for ULI M1575/M5249/M5288/M5229 southbridge devices, plus primary-bus device exclusion policy.

Important symbols/configuration: PIRQ-to-8259 routing table, machine gating via `is_quirk_valid()`, multiple `DECLARE_PCI_FIXUP_*` hooks for bridge, SATA, PATA, RTC/trigger programming, special HPCD/Nemo variations, and `uli_init()` which installs `ppc_md.pci_exclude_device`.

Dependencies: PCI fixup framework, board `machine_is()` predicates, RTC CMOS macros, OF IRQ parsing for the HPCD SATA interrupt repair, `fsl_pci_primary`.

Integration role: compensates for southbridge firmware/hardware mismatches on several Freescale reference boards and filters out unwanted modem/HDA functions.

Risks: extremely board-specific magic offsets and IRQ mappings. `uli_init()` walks parent nodes assuming a `"uli1575"` node exists; behavior on malformed DTs is fragile. RTC setup relies on side effects through bridge dummy reads.

Study notes: this is a classic post-enumeration quirk file; read fixups in execution order: early bridge class/command, header-time routing/class corrections, final RTC/IRQ cleanup, then resume hooks.
