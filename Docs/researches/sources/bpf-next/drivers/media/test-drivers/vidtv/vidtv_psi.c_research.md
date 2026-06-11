# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_psi.c

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_psi.c`
- Purpose: implements MPEG PSI/SI object construction, ownership, length recomputation, CRC generation, and TS packetization for PAT/PMT/SDT/NIT/EIT plus descriptor loops; key paths are `vidtv_psi_ts_psi_write_into()`, `vidtv_psi_desc_write_into()`, per-table `*_update_sec_len()` and `*_write_into()` helpers, using `vidtv_common` bounded copy/set helpers and `vidtv_ts_inc_cc()`.
- Risks/study notes: code deliberately avoids multi-section splitting, so `MAX_SECTION_LEN`/`EIT_MAX_SECTION_LEN` handling drops whole assigned lists when oversized; wire structs are serialized by skipping embedded pointers manually, so `sizeof(...) - sizeof(pointer)` patterns are ABI-critical; `vidtv_psi_nit_table_update_sec_len()` accumulates `transport_loop_len` cumulatively inside the loop, which looks safe for one transport but overcounts if multiple transports are ever linked.
