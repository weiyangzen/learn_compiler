# Research: sources/bpf-next/include/uapi/linux/fdreg.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fdreg.h`
- Purpose: low-level floppy controller register offsets, status bits, command opcodes, DMA command IDs, and FDC version codes.
- Important symbols: register numbers (`FD_DOR`, `FD_STATUS`, `FD_DATA`), status masks (`STATUS_*`, `ST0_*`..`ST3_*`), command opcodes (`FD_READ`, `FD_WRITE`, `FD_CONFIGURE`, etc.), and controller version IDs (`FDC_82077`, `FDC_82078`, ...).
- Dependencies/integration/risk: pure constants header with no includes; mostly relevant to low-level floppy tooling or code that uses `FDRAWCMD`. Risk is hardware/legacy specificity and opaque magic-number semantics.
