# Research: sources/bpf-next/drivers/dax/dax-private.h

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/dax-private.h`
- Internal DAX core data-model header.
- Important symbols: `struct dax_region`, `struct dax_mapping`, `struct dev_dax_range`, `struct dev_dax`, `run_dax()`, `dax_pgoff_to_phys()`, and `dax_align_valid()`.
- Integration role: defines the private objects manipulated by `bus.c`, `device.c`, `fsdev.c`, `kmem.c`, and `super.c`.
- Risks / study notes: `dev_dax` combines persistent configuration, runtime device object, page-map ownership, and per-range metadata. Alignment rules are architecture/config dependent and materially affect mmap ABI.
