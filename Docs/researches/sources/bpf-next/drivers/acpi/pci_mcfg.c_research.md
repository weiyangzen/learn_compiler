# Research: sources/bpf-next/drivers/acpi/pci_mcfg.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pci_mcfg.c`
Purpose: Parses ACPI MCFG, stores ECAM ranges, and resolves PCI config-space mapping and ECAM ops for ACPI PCI roots.

Important symbols/configuration:
- `struct mcfg_entry` stores MCFG segment, bus range, and base physical address.
- `pci_mcfg_list` caches parsed MCFG allocations.
- Under `CONFIG_PCI_QUIRKS`, `struct mcfg_fixup` and `mcfg_quirks[]` override ECAM ops or config resources for known platforms.

Dependencies/integration:
- Uses ACPI table parser via `acpi_table_parse(ACPI_SIG_MCFG, pci_mcfg_parse)`.
- Feeds `pci_mcfg_lookup()` consumers with `cfgres` and `pci_ecam_ops`.
- Depends on `struct acpi_pci_root` fields `segment`, `secondary`, and optional `_CBA`-derived `mcfg_addr`.

Risks:
- Lookup silently uses the last matching list entry for a segment/range; there is no duplicate/conflict handling.
- If firmware supplies no valid base and no quirk fabricates one, lookup fails with `-ENXIO`.
- Quirk matching is strict on OEM IDs/table IDs/revision/segment/bus range; small firmware variations can bypass needed fixups.

Study notes:
- `_CBA` address wins over MCFG table lookup.
- Default ops are `pci_generic_ecam_ops`; quirks can swap both ops and the backing resource window.
- `pci_mcfg_parse()` bulk-allocates an array of entries and links them into `pci_mcfg_list`.
