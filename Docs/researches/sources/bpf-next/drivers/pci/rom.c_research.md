# Research: sources/bpf-next/drivers/pci/rom.c

Source group: `group-002963-c3b396b5afd7`
Grouped report: `Docs/researches/groups/group-002963-c3b396b5afd7_research.md`

## `sources/bpf-next/drivers/pci/rom.c`

Purpose: generic PCI option ROM enable/map/size-detect/unmap helpers. It handles ROM BAR enable/disable, shadow-ROM exceptions, mapping into kernel virtual space, and scanning concatenated PCI ROM images to determine actual payload length.

Important symbols/configuration:
- `pci_enable_rom()` programs the ROM BAR with the resource-derived bus address and sets `PCI_ROM_ADDRESS_ENABLE`. It deliberately rewrites the address because some devices report zero when the ROM BAR is disabled.
- `pci_disable_rom()` clears only the ROM enable bit.
- `pci_get_rom_size()` parses the ROM in-place:
  - checks `0xAA55` image header
  - follows the pointer at offset `24` to the `PCIR` structure (`0x52494350`)
  - reads image length from `pds + 16` in 512-byte units
  - uses bit 7 of `pds + 21` as the last-image marker
  - stops at invalid headers or resource-window boundary
- `pci_map_rom()` ensures the ROM resource is assigned, enables decoding, `ioremap()`s the window, then shrinks the reported size to the true image size returned by `pci_get_rom_size()`.
- `pci_unmap_rom()` `iounmap()`s and restores ROM decode state unless the ROM was already permanently enabled.

Dependencies/integration role:
- Uses PCI resource assignment and host-bridge bus/resource translation (`pcibios_resource_to_bus`), config-space access, and MMIO mapping.
- Callers get a best-effort ROM image view without having to understand shadow ROM vs actual ROM BAR details.

Risks:
- Enabling ROM decode may interfere with MMIO/register decodes on devices sharing address decoders; the file comment calls this out explicitly.
- Size probing trusts ROM internal structures enough to walk chained images, but clamps to the allocated resource window because some ROMs report bad sizes.
- The return convention is slightly old-style: `pci_enable_rom()` returns `-1` for “no ROM flags” instead of a structured errno.

Study notes:
- The logic distinguishes “PCI window size” from “actual ROM image size”; callers that copy the ROM should use the returned adjusted `*size`.
- Shadow ROMs short-circuit both enable and disable paths, so ROM access semantics differ depending on `IORESOURCE_ROM_SHADOW`.
