# Research: sources/bpf-next/include/uapi/scsi/fc/fc_els.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/scsi/fc/fc_els.h`
- Purpose: UAPI definitions for Fibre Channel Enhanced Link Services payloads and descriptors: command opcodes, accept/reject payloads, login/logout/service-parameter structs, FPIN/RDF/EDC TLV descriptors, and helper macros for walking descriptor lists.
- Important symbols/config: `enum fc_els_cmd`, `FC_ELS_CMDS_INIT`; reject enums `fc_els_rjt_reason` / `fc_els_rjt_explan`; generic TLV ABI via `struct fc_tlv_desc`, `FC_TLV_DESC_HDR_SZ`, `FC_TLV_DESC_LENGTH_FROM_SZ`, `FC_TLV_DESC_SZ_FROM_LENGTH`, `fc_tlv_next_desc()`. Many protocol payloads use `__attribute__((__packed__))`, flexible arrays, and big-endian fields (`__be16/__be32/__be64`).
- Dependencies: includes `<linux/types.h>`, `<asm/byteorder.h>`, and `offsetof` from either kernel or libc headers. It also references `FC_MIN_MAX_PAYLOAD` / `FC_MAX_PAYLOAD` without including `fc_fs.h`, so include order matters for consumers.
- Integration role: shared ABI between kernel FC transport code and userspace tooling/decoders that need exact ELS frame layouts, especially login flows (`fc_els_flogi`/`fc_els_csp`), name/discovery flows (`RNID`, `RPL`, `RPS`, `RLS`), and newer diagnostic/notification flows (`FPIN`, `RDF`, `EDC`).
- Risks: header explicitly asks multiple decode-table macros to stay in sync with enums; drift would break debug/trace decoding. `fc_tlv_next_desc()` does pointer arithmetic on a `void *` GNU extension and trusts on-wire `desc_len`, so malformed lengths can overrun if callers do not bounds-check. Shared bit values in `sp_features` mean interpretation depends on message context.
- Study notes: focus on three layers: basic ELS opcodes, common service parameter/login structs, then TLV-based diagnostic extensions. `__struct_group` + `_Static_assert` around `fc_df_desc_fpin_reg`, `fc_els_rdf`, and `fc_els_rdf_resp` are ABI-guarding patterns worth remembering.
