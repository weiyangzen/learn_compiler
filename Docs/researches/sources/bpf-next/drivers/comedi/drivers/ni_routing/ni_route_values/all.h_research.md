# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values/all.h

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values/all.h`
- Purpose: generated extern header for all family route-value tables.
- Important symbols: externs for `ni_660x_route_values`, `ni_eseries_route_values`, `ni_mseries_route_values`.
- Dependencies: includes `../ni_route_values.h`.
- Integration role: lets the aggregator and any other translation unit reference family tables without duplicating declarations.
- Risks: generated list must stay in sync with actual family files; stale externs would fail build or hide new families.
- Study notes: very thin glue layer, but part of the generation pipeline contract.
