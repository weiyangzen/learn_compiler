# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-queue.h

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-queue.h`
- Purpose: queue-side data structures and helper macros for buffer ownership tracking.
- Important symbols: `struct ipu7_isys_queue` holds vb2 queue plus `active`/`incoming` lists and firmware output-pin index; `struct ipu7_isys_video_buffer` extends `vb2_v4l2_buffer` with internal buffer node and DMA address.
- Configuration: buffer-list flags `IPU_ISYS_BUFFER_LIST_FL_*` encode whether drained lists should go back to active/incoming and whether vb2 completion should be signaled.
- Integration role: shared contract between queue code, video streaming code, and ISR completion path.
- Risks: only one DMA address is stored per video buffer, so the implementation is effectively single-plane despite vb2 abstractions.
- Study notes: the helper macros show the layering: vb2 buffer -> video buffer -> internal `ipu7_isys_buffer`.
