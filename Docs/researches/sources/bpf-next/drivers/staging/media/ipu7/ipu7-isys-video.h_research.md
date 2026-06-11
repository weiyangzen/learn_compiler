# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-video.h

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-video.h`
- Purpose: video-node and stream object declarations for the ISYS capture side.
- Important symbols: `struct ipu7_isys_stream` is the central shared stream state, with mutex, completions, output-pin callbacks, queue list, VC, source entity, and sequence/TSC tracking; `struct ipu7_isys_video` is one capture node bound to a queue and optional CSI-2 receiver.
- Configuration: `IPU_INSYS_OUTPUT_PINS` is 11; `IPU_ISYS_MAX_PARALLEL_SOF` is 2, limiting the depth of SOF timestamp history used for sequence reconstruction.
- Integration role: shared state across video ioctl paths, queue submission, firmware responses, and CSI2 ISR-generated SOF/EOF events.
- Risks: only two SOF timestamps are retained, so high-latency completion matching may fall back to approximate sequence assignment.
- Study notes: one firmware stream corresponds to one CSI VC and may fan out to multiple video queues.
