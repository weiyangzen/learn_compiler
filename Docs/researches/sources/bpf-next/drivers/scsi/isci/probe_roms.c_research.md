# Research: sources/bpf-next/drivers/scsi/isci/probe_roms.c

Source group: `group-003214-3261b755b446`
Grouped report: `Docs/researches/groups/group-003214-3261b755b446_research.md`

## `sources/bpf-next/drivers/scsi/isci/probe_roms.c`
- Purpose: loads OEM configuration data for the controller from option ROM, firmware file, or EFI variable storage.
- Important symbols: `isci_request_oprom()`, `isci_request_firmware()`, `isci_get_efi_var()`, and helper `get_efi()`.
- Configuration/ABI details: parses `struct isci_oem_hdr` and `struct isci_orom`, validates signatures (`ISCI_OEM_SIG`, `ISCI_ROM_SIG`) and additive checksum, and for non-`c0`/`c1` silicon overrides `afe_tx_amp_control[0..3]` to `0xe7c03`.
- Dependencies: Linux PCI BIOS ROM mapping (`pci_map_biosrom`), firmware loader API, EFI variable API, and ROM definitions from `probe_roms.h`.
- Integration role: supplies the persistent per-controller OEM parameters consumed later by host/port/PHY initialization and port-configuration mode selection.
- Risks: `isci_request_firmware()` takes `const struct firmware *fw` but then calls `request_firmware(&fw, ...)` and `release_firmware(fw)` itself, so the parameter is effectively output-only despite its signature. ROM scanning is permissive and continues after checksum/signature failures until end-of-ROM. Returned EFI pointer aliases the allocated buffer directly, so lifetime relies on `devm_kzalloc()` ownership.
- Study notes: the three retrieval paths are structurally parallel: acquire bytes, validate outer OEM header, validate inner ROM signature, then hand back an `isci_orom`.
