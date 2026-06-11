# Research: sources/bpf-next/drivers/scsi/mvme147.h

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mvme147.h`
- Purpose: small header carrying MVME147-specific queue-depth defaults and legacy function prototypes.
- Important symbols: `CMD_PER_LUN`, `CAN_QUEUE`, and the old-style `mvme147_detect()` / `mvme147_release()` declarations.
- Dependencies: basic Linux types and SCSI host declarations from includers.
- Integration role: configuration shim for the MVME147 front-end.
- Risks: the declared detect/release prototypes do not match the visible module’s actual init/exit style, so this header is partly historical baggage.
- Study notes: the practical value here is the queue-depth constants; most logic is in `mvme147.c`.
