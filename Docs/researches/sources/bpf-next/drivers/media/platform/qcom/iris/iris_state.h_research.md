# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_state.h

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_state.h`
Defines the core and instance state machines, sub-state bitmask meanings, and public state helper prototypes. The ASCII diagrams are useful study material because they document intended legal transitions more clearly than call sites do. This header is semantically important: many runtime checks in `iris_vb2.c`, `iris_vdec.c`, `iris_venc.c`, and `iris_vidc.c` rely on these enums/bit flags matching firmware event sequencing.
