# Research: sources/bpf-next/drivers/dax/bus.h

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/bus.h`
- Public internal header for DAX backends and region creators.
- Important symbols: DAX resource flags `IORESOURCE_DAX_STATIC` / `IORESOURCE_DAX_KMEM`, `struct dev_dax_data`, `struct dax_device_driver`, driver registration helpers, and HMEM platform wrapper type.
- Integration role: shared contract between DAX core and backends such as PMEM, CXL, HMEM, device-dax, fsdev-dax, and kmem.
- Risks / study notes: `dev_dax_data` ownership expectations are subtle; static regions may provide a `pgmap`, dynamic ones should not. Driver `type` controls bus matching and backend exclusivity.
