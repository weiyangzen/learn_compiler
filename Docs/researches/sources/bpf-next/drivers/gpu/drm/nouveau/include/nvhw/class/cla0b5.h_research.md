# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cla0b5.h

Source group: `group-001731-899e9ac36c0b`
Grouped report: `Docs/researches/groups/group-001731-899e9ac36c0b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cla0b5.h`
- Purpose: advanced copy/DMA class with physical-address support, semaphore reduction, optional remap, and local/sysmem target selection.
- Important symbols: `NVA0B5_SET_SRC_PHYS_MODE`/`SET_DST_PHYS_MODE` choose local FB vs coherent/noncoherent sysmem; `NVA0B5_LAUNCH_DMA` is the main control word, combining transfer mode, flush, semaphore type, interrupt type, layouts, remap enable, L2 bypass, virtual/physical addressing, and reduction semantics; `OFFSET_*`, `PITCH_*`, `LINE_*` describe the copy; `SET_REMAP_CONST_*` and `SET_REMAP_COMPONENTS` implement component swizzle/constant insertion.
- Dependencies/configuration: callers must supply correct source/destination addressing mode and only enable remap/reduction with matching buffer formats and semaphore memory.
- Integration role: richer successor to simple mem2mem DMA classes, suitable for format-aware copies and GPU-side atomic/reduction signaling.
- Risks/study notes: `LAUNCH_DMA` is overloaded and easy to misprogram. Physical-vs-virtual mode, coherent-vs-noncoherent sysmem, and reduction signedness each affect correctness. The remap component matrix deserves separate study because it is effectively a mini format-conversion stage.
