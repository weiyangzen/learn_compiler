# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_datain_values.h

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_datain_values.h`
- Purpose: exports DataIN request allocation and value-generation APIs.
- Important symbols: prototypes for `iscsit_allocate_datain_req()`, attach/free helpers, `iscsit_get_datain_req()`, and `iscsit_get_datain_values()`.
- Dependencies: opaque `struct iscsit_cmd`, `struct iscsi_datain`, and `struct iscsi_datain_req`.
- Integration role: small interface boundary between response-path code and DataIN layout logic.
- Risks: header does not document ownership/lifetime rules; callers need to know list locking discipline from implementation.
- Study notes: use together with `iscsi_target_datain_values.c`; the header alone is intentionally thin.
