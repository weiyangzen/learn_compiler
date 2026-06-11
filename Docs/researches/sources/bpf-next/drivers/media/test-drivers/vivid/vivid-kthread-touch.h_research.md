# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-touch.h

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-touch.h`
Public touch-thread prototypes, but the header guard is `_VIVID_KTHREAD_CAP_H_`, not touch-specific. That creates a real include-guard collision with `vivid-kthread-cap.h`, so include order can suppress one header’s declarations.
