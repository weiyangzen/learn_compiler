# Research: sources/bpf-next/drivers/accel/ivpu/vpu_jsm_api.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/vpu_jsm_api.h`
- Purpose: major shared ABI for runtime JSM IPC, including message enums, payload layouts, job queue formats, scheduling/logging structures, metric-streaming descriptors, and status codes.
- Important symbols: version `3.33.0`; status code range `0xE..0x1F` means engine reset required; `struct vpu_job_queue_entry`, `struct vpu_job_queue_header`, and `struct vpu_job_queue` define the submission ring layout used by `ivpu_job.c`; numerous `VPU_JSM_MSG_*` enums and payload structs define the firmware wire contract.
- Dependencies: packed to 8-byte alignment; intended for shared host/firmware inclusion.
- Integration role: most IVPU runtime modules depend on this file directly or indirectly for binary layout and semantic constants.
- Risks: many fields are overloaded across scheduling modes; comments document deprecated aliases and compatibility fields that still affect layout; host must honor 64B alignment for `struct vpu_jsm_msg`.
- Study notes: this header is the best single source for understanding how job submission, HWS queues, tracing, native fences, metric streaming, and power control are encoded on the wire.
