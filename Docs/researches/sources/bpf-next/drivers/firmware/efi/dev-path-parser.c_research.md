# Research: sources/bpf-next/drivers/firmware/efi/dev-path-parser.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/dev-path-parser.c`
- Purpose: EFI device-path parser that resolves ACPI/PPCI/end nodes into instantiated Linux `struct device *`.
- Important symbols: `parse_acpi_path()`, `parse_pci_path()`, `parse_end_path()`, public `efi_get_device_by_path()`.
- Dependencies: ACPI namespace iteration/matching, PCI child lookup, EFI device path node definitions.
- Integration role: lookup primitive used by Apple property unmarshalling and any other EFI-device-path-to-device bridge.
- Risks: supports only a narrow node set visible here (ACPI, PCI, END); everything else returns `-ENOTSUPP`. Caller must manage `put_device()` and consumed length carefully.
