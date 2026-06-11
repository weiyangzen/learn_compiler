# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_vl.h

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_vl.h`
- Purpose: compile-time wrapper header for VL support.
- Important symbols: exported VL operations `sja1105_vl_redirect`, `sja1105_vl_delete`, `sja1105_vl_gate`, `sja1105_vl_stats`.
- Dependencies/integration: enabled branch depends on `sja1105.h`; disabled branch reports `EOPNOTSUPP` via `extack`.
- Risks: when VL support is compiled out, callers receive hard failures rather than degraded behavior.
- Study notes: minimal API surface; all substantive logic is in `sja1105_vl.c`.
