# Research: sources/bpf-next/drivers/scsi/snic/vnic_snic.h

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/snic/vnic_snic.h`
- Purpose: captures SNIC-specific configuration limits and the on-device SCSI configuration structure.
- Important symbols: min/max macros for descriptor count, max data field size, I/O throttle count, port-down timeout/retries, and LUNs per target; `struct vnic_snic_config` contains runtime-configurable fields such as `wq_enet_desc_count`, `io_throttle_count`, `maxdatafieldsize`, interrupt timer settings, `xpt_type`, and `hid`.
- Dependencies: standalone data definition header.
- Integration role: likely overlays a device-specific config region and constrains validation code elsewhere.
- Risks: packed layout matters even though no `__packed` is present; field widths such as `u16 maxdatafieldsize` and `u8 intr_timer_type` suggest hardware ABI expectations.
- Study notes: the range macros are the only visible validation contract here; check callers for enforcement.
