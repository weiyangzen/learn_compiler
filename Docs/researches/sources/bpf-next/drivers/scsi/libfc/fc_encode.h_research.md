# Research: sources/bpf-next/drivers/scsi/libfc/fc_encode.h

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_encode.h`
- Purpose: inline frame-construction helpers for FC ELS, Name Server CT, and FDMI management requests.
- Important symbols: `FC_FCTL_REQ`, `FC_FCTL_RESP`, `struct fc_ct_req`, and helper families `fc_ct_ns_fill()`, `fc_ct_ms_fill()`, `fc_ct_fill()`, `fc_els_fill()`, plus specific fillers like `fc_plogi_fill()`, `fc_flogi_fill()`, `fc_prli_fill()`, `fc_scr_fill()`.
- Dependencies: FC protocol headers, host attribute accessors (`fc_host_*`), `init_utsname()`, and `get/put_unaligned_be*` helpers for wire-format writes.
- Integration role: centralizes wire-format population so higher layers can allocate a frame, call a fill helper, and hand it to `fc_elsct_send()` or related transmit code without duplicating protocol encoding.
- Risks: many request sizes are manually computed, especially FDMI attribute blocks; the code assumes sufficient frame allocation size and correct host string lengths; protocol correctness depends on careful big-endian field packing.
- Study notes: `fc_ct_ms_fill()` is especially dense and exposes most FDMI v1/v2 attribute coverage; `fc_els_fill()` only supports the visible subset of ELS opcodes and returns `-EINVAL` otherwise.
