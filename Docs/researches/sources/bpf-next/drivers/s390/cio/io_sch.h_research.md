# Research: sources/bpf-next/drivers/s390/cio/io_sch.h

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/io_sch.h`
- Purpose: core private declarations for I/O subchannels and CCW device internals.
- Important symbols: `struct io_subchannel_private`, `struct ccw_request`, `struct senseid`, `enum cdev_todo`, `struct ccw_device_dma_area`, `struct ccw_device_private`.
- Dependencies: CSS, ORB, IRQ, `ccwdev` ABI, and QDIO hooks.
- Integration role: this is the shared contract between FSM, request engines, recognition, PGID verify, QDIO hookup, and low-level I/O handlers.
- Risks: many packed bitfields (`options`, `flags`) are stateful cross-file protocol; small semantic differences between `options.*` and `flags.*` are important. DMA area contents are reused for multiple request types.
- Study notes: most of the repository subset hangs off `ccw_device_private`; understanding its masks and flag bits is prerequisite for the other files.
