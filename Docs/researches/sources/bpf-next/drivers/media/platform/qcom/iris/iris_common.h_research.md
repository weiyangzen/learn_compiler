# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_common.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_common.h`
- Purpose: exports the shared instance helpers used outside this compilation unit.
- Important symbols/config: prototypes for VB2 translation, timestamp metadata capture, streamon handlers, and plane streamoff.
- Dependencies/integration: minimal surface tying instance code to buffer/common flow.
- Risks/study notes: no local types included here; consumers must already have VB2/V4L2 and instance-related definitions in scope.
