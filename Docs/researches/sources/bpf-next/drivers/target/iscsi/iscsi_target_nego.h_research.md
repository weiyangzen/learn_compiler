# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_nego.h

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_nego.h`
- Purpose: public declarations for negotiation helpers and value-format constants.
- Important symbols: `DECIMAL`, `HEX`, `BASE64`; parser helpers; login validation/portal lookup/negotiation entry points; `iscsi_conn_auth_required()`.
- Dependencies: opaque connection/login/NP types.
- Integration role: shared boundary for login, auth, and text-parameter code.
- Risks: numeric encoding constants are reused in auth parsing and must match caller expectations.
- Study notes: compact header; most semantics are in `iscsi_target_nego.c`.
