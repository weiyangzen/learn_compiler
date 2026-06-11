# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-common.h

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-common.h`
- Purpose: Basic MMAL message-layer enums and shared structs.
- Key symbols: `enum mmal_msg_status` enumerating protocol status codes; `struct mmal_rect`.
- Integration role: foundational wire-format pieces reused by more specific MMAL message headers.
- Study notes: status names mirror errno-like semantics but are protocol-local enums, not Linux errno values.
