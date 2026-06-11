# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_hwseq.h

Source group: `group-001427-4d7bc205f01c`
Grouped report: `Docs/researches/groups/group-001427-4d7bc205f01c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_hwseq.h`
- Purpose: Declaration surface for DCN2 sequencing helpers visible in the provided implementation subset.
- Important symbols/configuration:
  - Declares DCN2-specific functionality for change detection, front-end programming, ODM updates, GSL locking, blend/shaper/3DLUT programming, DSC power gating, writeback, VM init, DMData, FPGA init, and blank-pattern generation.
  - Compared with the DCN1 header, this interface is broader and exposes newer-generation concerns directly.
- Dependencies:
  - Includes `hw_sequencer_private.h`; all prototypes depend on shared display-core state and hardware block structures defined elsewhere.
- Integration role: Acts as the module API for DCN2 sequencing and as the prototype source for any generation-specific constructor/binding layer not shown in this prompt.
- Risks:
  - Like the DCN1 header, it lists more capability than any one caller likely needs; understanding call ownership requires pairing it with the function-table constructor in the relevant init file.
  - Some semantics are subtle from names alone, especially `detect_pipe_changes`, `setup_gsl_group_as_lock`, and `post_unlock_reset_opp`.
- Study notes:
  - Read this header as a feature map for what DCN2 adds over DCN1: ODM, GSL, writeback, DSC/VM plumbing, richer color pipeline, and diff-based update machinery.
