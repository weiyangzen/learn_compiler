# Research: sources/bpf-next/drivers/scsi/arm/arm_scsi.h

Source group: `group-003178-5ebd9203f8e5`
Grouped report: `Docs/researches/groups/group-003178-5ebd9203f8e5_research.md`

## `sources/bpf-next/drivers/scsi/arm/arm_scsi.h`
Small ARM SCSI helper header that wraps `struct scsi_pointer` handling and SG traversal for older ARM SCSI LLDDs.

Important symbols/configuration:
- `struct arm_cmd_priv` extends each `scsi_cmnd` with private `scsi_pointer` state; `acornscsi_template.cmd_size` allocates this.
- `arm_scsi_pointer()` retrieves that per-command state.
- Helpers: `copy_SCp_to_sg`, `next_SCp`, `get_next_SCp_byte`, `put_next_SCp_byte`, `init_SCp`.
- `BELT_AND_BRACES` enables extra runtime checking that recomputes total SG length and warns/fixes if `scsi_bufflen()` disagrees.

Dependencies and integration role:
- Used by `acornscsi.c` to snapshot/restore transfer state across disconnects and reconnects.
- Depends on Linux SG APIs and `scsi_cmd_priv()` allocation semantics.

Risks:
- Comments admit this area is legacy and imperfect; `copy_SCp_to_sg` still has a `BUG_ON`.
- `init_SCp` mutates `phase` to a length value, reflecting old `scsi_pointer` usage patterns that are easy to misread.
- The “naive fixup” for mismatched buffer lengths can mask upstream issues.

Study notes:
- This header explains how `acornscsi` can save and restore partial transfer state across disconnects without re-deriving SG position.
- Read `init_SCp` before following any `host->scsi.SCp` updates in the main driver.
