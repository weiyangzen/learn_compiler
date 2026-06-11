# Research: sources/bpf-next/drivers/dax/Makefile

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/Makefile`
- Declares DAX object composition and config-based module inclusion.
- Important symbols/config: `dax-y := super.o bus.o`, per-driver object lists for `device_dax`, `dax_pmem`, `dax_cxl`, and `fsdev_dax`.
- Integration role: build graph shows `super.o` and `bus.o` are the shared DAX core, while backends layer on top.
- Risks / study notes: no special ordering beyond object grouping here, so initcall order from source files controls runtime sequencing.
