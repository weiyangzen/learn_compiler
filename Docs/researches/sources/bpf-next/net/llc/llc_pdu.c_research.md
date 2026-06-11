# Research: sources/bpf-next/net/llc/llc_pdu.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_pdu.c`
- Purpose: raw bitfield-level LLC PDU construction and decode helpers for I/S/U frames and FRMR payloads.
- Important symbols: builders like `llc_pdu_init_as_i_cmd()`, `llc_pdu_init_as_rr/rnr/rej_*()`, `llc_pdu_init_as_sabme_cmd()`, `llc_pdu_init_as_dm/ua/frmr_rsp()`, plus `llc_pdu_set_cmd_rsp()`, `llc_pdu_set_pf_bit()`, and `llc_pdu_decode_pf_bit()`.
- Dependencies: depends on layout macros/structs from `net/llc_pdu.h` and `struct sk_buff` data already pointing at LLC headers.
- Integration role: all SAP/connection/station action code uses these helpers to serialize protocol state into wire-format control fields.
- Risks/study notes: this file is protocol-bit critical. `llc_pdu_set_cmd_rsp()` only ORs the SSAP bit, so it reliably promotes to response but does not clear a preexisting response bit back to command. `llc_pdu_set_pf_bit()` for U frames uses `|=` with the prior value, which appears unable to clear an already-set PF bit; that is worth verifying against callers. FRMR construction appends `sizeof(struct llc_frmr_info)` via `skb_put()` and assumes the skb has enough tailroom.
