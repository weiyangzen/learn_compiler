# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_device.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_device.h`
Purpose: core device/IP/pipe type definitions and shared helpers. Important symbols: GPU/IP enums, `struct lima_ip`, `struct lima_device`, `to_lima_dev()`, and `lima_poll_timeout()`. Integration role: foundational header for nearly every Lima source file. Risks/study notes: `lima_ip.data` union is reused for unrelated purposes depending on IP type, so callers must follow the IP-specific contract. `lima_poll_timeout()` is a custom helper used in several reset flows.
