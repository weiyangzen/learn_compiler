# Research: sources/bpf-next/drivers/target/target_core_pr.h

Source group: `group-003358-9e675b381a62`
Grouped report: `Docs/researches/groups/group-003358-9e675b381a62_research.md`

## `sources/bpf-next/drivers/target/target_core_pr.h`
Small public header for reservation support. It defines the wire-level constants for `PERSISTENT_RESERVE_OUT` and `PERSISTENT_RESERVE_IN` service actions, supported scope/type codes, and APTPL string buffer sizes.

Important symbols are the `PRO_*`, `PRI_*`, `PR_SCOPE_LU_SCOPE`, and `PR_TYPE_*` macros. Exported APIs include the SPC-2 reservation entry points, APTPL registration helpers, PR emulation entry points, `target_check_reservation`, and `core_scsi3_pr_dump_type`.

Dependencies are minimal: Linux types plus `target_core_base.h` for the target-core data structures referenced by prototypes. This header is the contract between target-core reservation logic and the rest of the subsystem.

Integration role: centralizes the SCSI reservation opcode/service-action constants so both parser and backend code can use stable symbolic names. It also exposes the PR module’s externally callable lifecycle functions.

Risks/study notes: constants claim SPC-5 table origins while implementation comments often cite older SPC-4 revisions; when reading behavior, trust the `.c` code paths over the header. There is no struct definition here, so lifecycle details must be studied in `target_core_pr.c` and the base headers.
