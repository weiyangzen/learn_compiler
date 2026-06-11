# Research: sources/bpf-next/drivers/fsi/Kconfig

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/Kconfig`
- Purpose: configuration surface for the FSI subsystem, its masters, and client drivers.
- Important symbols/configuration: top-level `FSI` depends on `OF` and selects `CRC4`; optional drivers include GPIO, hub, AST ColdFire, AST2600 Aspeed, I2CR masters, plus `FSI_SCOM`, `FSI_SBEFIFO`, `FSI_OCC`, and `I2CR_SCOM`. `FSI_NEW_DEV_NODE` changes `/dev` layout and legacy numbering behavior.
- Dependencies/integration: build-time enablement gates the corresponding objects in `drivers/fsi/Makefile`.
- Risks: `FSI_NEW_DEV_NODE` is user-visible ABI-affecting behavior; help text explicitly warns about userspace compatibility and numbering offsets.
- Study notes: reading this first helps frame which runtime branches in `fsi-core.c` are compatibility or subsystem-plumbing concerns versus hardware-driver logic.
