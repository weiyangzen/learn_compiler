# Research: sources/bpf-next/drivers/gpu/nova-core/vbios.rs

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/vbios.rs`
VBIOS ROM scanner/parser that walks chained BIOS images out of BAR0, recognizes PCI-AT and FWSEC images, finds the BIT token that points at Falcon data, builds a PMU lookup table, and finally exposes the FWSEC ucode/signature payload through `FwSecBiosImage`. The top-level product is `Vbios { fwsec_image }`.

Important symbols are `VbiosIterator`, `BiosImage`, `PciRomHeader`, `PcirStruct`, `NpdeStruct`, `BitHeader`, `BitToken`, `PmuLookupTable`, `FwSecBiosBuilder`, and `FwSecBiosImage::{header,ucode,sigs}`. Risks are offset arithmetic and format assumptions across multiple image types, mandatory 4-byte ROM reads, and the bespoke correction for the BIT Falcon pointer’s assumption that PCI-AT and FWSEC images are contiguous in memory.
