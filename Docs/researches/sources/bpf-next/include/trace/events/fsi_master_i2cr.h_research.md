# Research: sources/bpf-next/include/trace/events/fsi_master_i2cr.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/fsi_master_i2cr.h`
- Purpose: I2C-responder FSI master tracepoints for command transport, read/write payloads, status words, and status-error reporting.
- Important symbols/config: events `i2cr_i2c_error`, `i2cr_read`, `i2cr_status`, `i2cr_status_error`, `i2cr_write`; they snapshot command/data byte arrays and identify the I2C bus/address.
- Dependencies/integration: depends on `struct i2c_client`; this is another transport-specific backend for FSI over an I2C-attached responder.
- Risks/study notes: output is raw-byte oriented and endianness-sensitive because command/data are copied as byte arrays; no symbolic decoding of status/error fields is provided here. Study with the transport protocol documentation rather than generic FSI semantics alone.
