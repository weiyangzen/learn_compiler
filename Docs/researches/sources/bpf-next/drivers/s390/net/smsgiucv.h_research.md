# Research: sources/bpf-next/drivers/s390/net/smsgiucv.h

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/smsgiucv.h`
- Purpose: tiny public header for the special-message callback API.
- Important symbols/configuration: `SMSGIUCV_DRV_NAME` and the two callback registration prototypes.
- Dependencies: none beyond standard C declarations.
- Integration role: shared contract between the core `smsgiucv` driver and consumer modules.
- Risks: API surface does not describe callback context; users must infer atomic/non-sleeping constraints from implementation.
- Study notes: intentionally minimal; all semantics live in `smsgiucv.c`.
