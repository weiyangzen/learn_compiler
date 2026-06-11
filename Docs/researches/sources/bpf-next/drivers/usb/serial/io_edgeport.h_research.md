# Research: sources/bpf-next/drivers/usb/serial/io_edgeport.h

Source group: `group-003452-a7bcce2aae51`
Grouped report: `Docs/researches/groups/group-003452-a7bcce2aae51_research.md`

## `sources/bpf-next/drivers/usb/serial/io_edgeport.h`
- Purpose: shared Edgeport product metadata definitions and small helper macros.
- Important symbols: `MAX_RS232_PORTS`, `LOW8`, `HIGH8`, and `struct edgeport_product_info`.
- Dependencies: includes `io_usbvend.h` for vendor-specific descriptor and compatibility definitions; `struct edgeport_product_info` embeds `struct edge_compatibility_bits`.
- Integration role: `io_edgeport.c` fills this structure from manufacturing/boot descriptors or EPiC compatibility data, then uses it to choose firmware images, advertise capabilities, and derive transport behavior.
- Risks: the bitfield block (`IsServer`, `IsRS232`, `IsRS422`, `IsRS485`) is layout-sensitive C structure data, so it is best treated as internal host state rather than an external wire format. LE fields such as `BootBuildNumber` and `FirmwareBuildNumber` require correct endian handling.
- Study notes: `iDownloadFile` and `EpicVer` are especially important because they drive the attach-time firmware path and EPiC feature gating.
