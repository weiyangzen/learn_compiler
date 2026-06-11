# Research: sources/bpf-next/drivers/mfd/ocelot.h

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/ocelot.h`
- Private Ocelot header: defines `struct ocelot_ddata`, exported transport/core entry points, and the CPU-endian-dependent `OCELOT_SPI_BYTE_ORDER` macros used during SPI interface setup.
- Study note: this header shows the layering clearly: transport supplies regmaps and padding state, core supplies reset and child-device creation.
