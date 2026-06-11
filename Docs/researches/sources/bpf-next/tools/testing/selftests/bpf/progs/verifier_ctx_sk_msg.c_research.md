# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ctx_sk_msg.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ctx_sk_msg.c`
- Purpose: validates `sk_msg_md` context field accessibility and direct packet access for `sk_msg`.
- Important symbols/config: positive field reads for family/IPs/ports/size; negatives for 64-bit read of `size`, past-end read, and misaligned read; packet read/write and overlapping-range checks cover `data`/`data_end`.
- Dependencies/integration: uses `offsetof(struct sk_msg_md, ...)`; two tests are oddly attached to `SEC("sk_skb")` while still describing SK_MSG IPv6 field access.
- Risks/study notes: field-size enforcement is strict and context-specific. Packet access cases mirror skb/xdp style verifier reasoning but on `sk_msg_md` packet pointers.
