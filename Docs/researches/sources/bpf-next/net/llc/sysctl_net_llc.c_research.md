# Research: sources/bpf-next/net/llc/sysctl_net_llc.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/sysctl_net_llc.c`
- Purpose: sysctl exposure for LLC timeout tuning.
- Important symbols: `llc2_timeout_table[]` with `ack`, `busy`, `p`, `rej`; `llc_sysctl_init()`/`llc_sysctl_exit()`.
- Dependencies: exports globals defined in `llc_conn.c` and uses `proc_dointvec_jiffies` for jiffies-based timeout parsing.
- Integration role: runtime tuning surface under `/proc/sys/net/llc/llc2/timeout/*`; also creates an empty `net/llc/station` directory node.
- Risks/study notes: registration is for `init_net`, not per-net namespaces. Partial registration failure calls `llc_sysctl_exit()` to unwind both tables.
