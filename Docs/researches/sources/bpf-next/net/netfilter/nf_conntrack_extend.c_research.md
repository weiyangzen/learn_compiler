# Research: sources/bpf-next/net/netfilter/nf_conntrack_extend.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_extend.c`
- Purpose: dynamic extension allocator/lookup for per-conntrack optional data blocks such as helper, NAT, seqadj, accounting, ecache, timestamps, timeout, labels, synproxy, and act_ct.
- Important symbols/configuration: `nf_ct_ext_type_len[]` is the extension catalog compiled by config; `nf_ct_ext_add()` grows/reallocates the extension blob on unconfirmed conntracks; `__nf_ct_ext_find()` enforces generation-id validity; `nf_conntrack_ext_genid` and `nf_ct_ext_bump_genid()` invalidate stale extension pointers across cleanup/reconfiguration.
- Dependencies/integration/risk/study notes: depends on many optional conntrack subsystems and on the core rule that extension reallocation must finish before confirmation. Risks are stale extension pointers during module/helper teardown, size/offset packing constraints (`u8` offsets), and the blunt `msleep(HZ)` grace in `nf_ct_ext_bump_genid()`. Study this alongside core insert/cleanup checks `nf_ct_ext_valid_pre/post`.
