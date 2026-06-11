# Research: sources/bpftrace/src/stdlib/include/linux/pkt_sched.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/include/linux/pkt_sched.h`
Purpose: vendored Linux UAPI header for traffic-control/qdisc ABIs; it defines the constants, enums, structs, and netlink attribute IDs needed to describe scheduler configuration and stats from userspace/BPF-side C. Important symbols: generic handle macros (`TC_H_*`), common stats/types (`tc_stats`, `tc_ratespec`, `tc_sizespec`), then a long series of qdisc-specific option/stat structs and `TCA_*` attribute enums for FIFO, PRIO, TBF, RED/GRED/CHOKE, HTB/HFSC, NETEM, MQPRIO, CODEL/FQ_CODEL/FQ/PIE/CAKE/TAPRIO/ETS, etc. Dependencies: `<linux/const.h>` and `<linux/types.h>` for ABI-stable integer types and `_BITUL`. Integration role: this is part of the stdlib header set shipped to compile BPF C snippets against kernel-like interfaces without depending on host headers at runtime. Risks/study notes: it is ABI-sensitive and heavily versioned by upstream Linux; many numeric enums must stay exact, comments note compatibility contracts with tools like `iproute2`, and the breadth of qdisc coverage implies it is included for completeness more than for direct use by most stdlib helpers.
