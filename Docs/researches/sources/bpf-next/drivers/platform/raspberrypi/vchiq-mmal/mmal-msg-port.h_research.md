# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-port.h

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-port.h`
- Purpose: MMAL port-type enums, capability flags, and the remote-facing `struct mmal_port`.
- Key symbols: `enum mmal_port_type`, capability bits such as `MMAL_PORT_CAPABILITY_PASSTHROUGH`, and fields for buffer counts/sizes, format, component, userdata.
- Integration role: represents MMAL component port metadata/configuration exchanged over the protocol.
- Risks/study notes: comments explicitly distinguish read-only informational fields from writable client-settable fields (`buffer_num`, `buffer_size`, `userdata`), which matters when reviewing message construction.
