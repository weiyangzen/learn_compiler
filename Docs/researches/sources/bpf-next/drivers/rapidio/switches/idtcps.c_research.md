# Research: sources/bpf-next/drivers/rapidio/switches/idtcps.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/rapidio/switches/idtcps.c`
- Purpose: Gen1 IDT CPS switch support with minimal routing and domain operations.
- Important symbols: `idtcps_route_add_entry/get_entry/clr_table`, `idtcps_set_domain/get_domain`, `idtcps_switch_ops`, and probe/remove hooks.
- Dependencies: relies on standard RapidIO routing CSRs and a single vendor register `IDTCPS_RIO_DOMAIN`; no custom EM hooks are provided.
- Integration role: supplies early-generation hardware-specific routing semantics, disables default routing at enumeration time, and sets link timeout value.
- Risks: no EM handling means recovery falls back entirely to generic subsystem behavior; routing clear and add code only handles `RIO_GLOBAL_TABLE`.
- Study notes: this is the simplest switch driver in the set and a good baseline before reading Gen2/Gen3 specializations.
