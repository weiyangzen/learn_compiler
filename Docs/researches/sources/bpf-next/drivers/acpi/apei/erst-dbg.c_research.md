# Research: sources/bpf-next/drivers/acpi/apei/erst-dbg.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/apei/erst-dbg.c`
- Purpose: misc-device debug interface for ERST persistent error records, intended for testing firmware and kernel ERST support.
- Important symbols/configuration: device `erst_dbg`, max payload `ERST_DBG_RECORD_LEN_MAX`, global buffer `erst_dbg_buf`, ioctl support for `APEI_ERST_CLEAR_RECORD` and `APEI_ERST_GET_RECORD_COUNT`, serialized read/write path under `erst_dbg_mutex`.
- Dependencies: ERST core exports such as `erst_get_record_id_begin()`, `erst_get_record_id_next()`, `erst_read_record()`, `erst_write()`, `erst_clear()`, plus miscdevice and CPER headers.
- Integration role: user space can iterate records by reading `/dev/erst_dbg`, inject raw CPER blobs by writing, and clear/query records with ioctls; open/release bracket record-id iteration state.
- Risks: this is privileged but intentionally sharp-edged. It trusts the written buffer to contain a coherent `cper_record_header` with `record_length == write size`; malformed but internally consistent records can still be persisted.
- Study notes: the read path is robust against concurrent record deletion by retrying on `-ENOENT`, and dynamically resizes its kernel buffer if firmware reports a larger record than expected.
