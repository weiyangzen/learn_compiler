# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_jsm_msg.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_jsm_msg.h`
- Purpose: public declarations for JSM IPC helper functions.
- Important symbols: exposes separate helpers for OS doorbells, HWS command queues, tracing, metric streamer, power/DCT, and dump operations.
- Dependencies: directly includes `vpu_jsm_api.h`, so users of this header see JSM ABI types such as `struct vpu_jsm_msg`.
- Integration role: narrow interface layer between policy code and firmware transport.
- Risks: header forward-declares `struct ivpu_device` only indirectly; consumers must include a definition elsewhere.
- Study notes: API surface mirrors the implementation closely, making this header a quick map of supported firmware commands.
