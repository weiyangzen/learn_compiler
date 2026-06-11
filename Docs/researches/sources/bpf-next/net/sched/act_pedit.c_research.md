# Research: sources/bpf-next/net/sched/act_pedit.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_pedit.c`
- Purpose: generic packet editor for arbitrary 32-bit field modification, with optional extended key metadata selecting header type and command (`SET`/`ADD`).
- Important symbols/deps: `tcf_pedit_init()` parses legacy `TCA_PEDIT_PARMS` or extended `TCA_PEDIT_PARMS_EX`, duplicates `tc_pedit_key[]`, parses `TCA_PEDIT_KEYS_EX`, sanitizes shifts, and precomputes `tcfp_off_max_hint`. Runtime editing in `tcf_pedit_act()` resolves header bases via `pedit_skb_hdr_offset()` / `pedit_l4_skb_offset()`, supports dynamic offsets via `offmask`/`at`, and writes back through `skb_store_bits()` when necessary.
- Risks/study notes: bounds logic is nontrivial and failures do not drop by default; the code increments overlimit stats and returns the configured control action. Offload only supports homogeneous command sets on the “probe” path. This file is a good place to study TC’s legacy-vs-extended netlink compatibility patterns.
