# Research: sources/bpf-next/drivers/scsi/libfc/fc_elsct.c

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_elsct.c`
- Purpose: small wrapper layer for sending FC ELS and CT requests and classifying their responses.
- Important symbols: `fc_elsct_send()`, `fc_elsct_init()`, and `fc_els_resp_type()`.
- Dependencies: `fc_encode.h` for payload construction, `fc_fill_fc_hdr()`, `fc_exch_seq_send()`, and FC header / CT / ELS definitions.
- Integration role: chooses ELS vs CT encoding based on opcode range, fills the FC header, and dispatches through the exchange manager with timeout/callback support; also exposes a helper for human-readable debug messages.
- Risks: opcode-range dispatch for ELS is simple and assumes all relevant ELS opcodes fall in the contiguous tested range; failures free the frame and return `NULL`, so callers must treat allocation/fill errors the same as send setup failure.
- Study notes: CT requests may rewrite `did` during `fc_ct_fill()` so the final FC header targets the correct well-known service.
