# Research: sources/bpf-next/drivers/s390/char/tape_class.h

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/tape_class.h`
- Purpose: declarations and small data structure for the tape class helper layer.
- Important symbols/config: `struct tape_class_device`, `TAPECLASS_NAME_LEN`, registration prototypes.
- Dependencies/integration/risks/study notes: comments define the intended class-device contract; visible inconsistency is the last parameter name in the prototype/comments (`node_name`) vs implementation usage as a mode/link name.
