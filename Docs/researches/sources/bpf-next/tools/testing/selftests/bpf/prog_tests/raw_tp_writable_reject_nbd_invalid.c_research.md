# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_writable_reject_nbd_invalid.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_writable_reject_nbd_invalid.c`
- Purpose: negative verifier/runtime test for raw-tracepoint-writable access beyond the end of `struct nbd_request`.
- Key symbols/config: hand-written instruction stream loads `ctx->buf`, reads one byte at offset `sizeof(struct nbd_request)`, loads as `BPF_PROG_TYPE_RAW_TRACEPOINT_WRITABLE`, and expects `bpf_raw_tracepoint_open("nbd_send_request", ...)` to fail.
- Dependencies/integration: direct `bpf_prog_load()`, `linux/nbd.h`, writable raw tracepoint attach path, verifier log buffer.
- Risks/study notes: distinguishes program load success from attach-time rejection; useful ABI-sensitive coverage around tracepoint buffer bounds.
