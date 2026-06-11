# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_cnfg.h

Source group: `group-003235-6a576da3deeb`
Grouped report: `Docs/researches/groups/group-003235-6a576da3deeb_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_cnfg.h`

- Purpose: protocol/header definition file for MPI3 configuration pages. It encodes page types/actions/address forms plus an extensive set of on-wire structs and bitfields for manufacturing, IO unit, IOC, driver, security, SAS, PCIe, enclosure, and device pages.
- Important symbols/configuration: `struct mpi3_config_request` and `struct mpi3_config_page_header` are the central request/header ABI. The many `MPI3_CONFIG_PAGETYPE_*`, `MPI3_CONFIG_ACTION_*`, and `*_PGAD_*` macros define how callers identify page classes and address specific instances. Most page structs use fixed-width little-endian fields and variable-length tails controlled by local `*_MAX` macros.
- Dependencies: relies on MPI core types not shown here, notably `union mpi3_sge_union` and `union mpi3_version_union`, and on Linux endianness types (`__le16`, `__le32`, `__le64`). Consumer code must include the companion MPI headers to get full type closure.
- Integration role: this is binary-contract material between driver and firmware. Any config-page read/write path in `mpi3mr` will marshal these exact layouts, and tooling/firmware-upgrade/debug utilities can parse the same definitions.
- Risks: ABI sensitivity is high. Flexible/templated pages are represented by compile-time maxima like `MPI3_MAN5_PHY_MAX`, `MPI3_IOUNIT11_PROFILE_MAX`, etc.; code that treats those as real hardware limits rather than header placeholders can mis-size allocations or mis-parse firmware data. There are some visible maintenance hazards such as duplicated macro definitions (`MPI3_MAN9_MIN_EXPANDERS`/`MAX_EXPANDERS`) and dense literal bit encodings that are easy to misuse.
- Study notes: start from `mpi3_config_request`, then group the pages by domain: manufacturing pages (`mpi3_man_page*`) describe board/platform inventory; IO unit/IOC/driver pages describe controller runtime policy; SAS/PCIe/device/enclosure pages describe discovered topology and capabilities. The header is best read as a schema catalog, not executable logic.
