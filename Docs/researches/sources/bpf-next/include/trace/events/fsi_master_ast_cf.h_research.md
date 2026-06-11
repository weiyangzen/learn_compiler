# Research: sources/bpf-next/include/trace/events/fsi_master_ast_cf.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/fsi_master_ast_cf.h`
- Purpose: AST CF coprocessor-backed FSI master tracepoints for command submission, responses, CRC retry paths, busy polling, and address command selection.
- Important symbols/config: events include `fsi_master_acf_send_request`, `_copro_response`, `_crc_rsp_error`, `_poll_response_busy`, and ABS/REL/SAME address command traces; message framing uses `struct fsi_msg`.
- Dependencies/integration: tied to `struct fsi_master_acf` and its coprocessor protocol. It reveals low-level command encoding (`msg/bits/rbits`) and response CRC handling.
- Risks/study notes: print strings include protocol-framed values rather than abstracted transactions; one response trace ends with `\n` in format, which differs from most tracepoints. Study retry/busy events to understand error recovery on this transport.
