# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge.h

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge.h`
- Purpose: master internal header for the `ddbridge` driver family.
- Important symbols: version string, global limits, link tagging macros, all major structs (`ddb_regmap`, `ddb_info`, `ddb_dma`, `ddb_dvb`, `ddb_i2c`, `ddb_port`, `ddb_link`, `ddb`), port/tuner type enums, TS quirk flags, and cross-file function prototypes.
- Integration role: this is the type-level map of the whole subsystem; nearly every `ddbridge` source includes it.
- Study note: `struct ddb_io` is typedef-aliased to both `ddb_input` and `ddb_output`, which explains why redirect logic can treat them symmetrically in core code.
