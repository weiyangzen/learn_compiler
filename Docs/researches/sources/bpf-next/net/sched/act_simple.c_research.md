# Research: sources/bpf-next/net/sched/act_simple.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_simple.c`
- Purpose: minimal example TC action; it stores a short string policy and logs `"string_packetcount"` on each packet.
- Important symbols/deps: `tcf_simp_init()` wires standard action allocation/replacement, `alloc_defdata()` bounds the user string to `SIMP_MAX_DATA`, and `reset_policy()` updates the action plus string. Runtime is just `tcf_simp_act()` printing via `pr_info()`.
- Risks/study notes: this is pedagogical, not production-oriented; per-packet logging is noisy and expensive. It uses locked `bstats_update()` rather than the newer per-CPU stats pattern seen elsewhere. Useful as the smallest reference for TC action lifecycle, dump format, and custom payload cleanup.
