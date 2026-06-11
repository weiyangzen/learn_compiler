# Research: sources/bpftool/include/uapi/linux/pkt_sched.h

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/include/uapi/linux/pkt_sched.h`
- Purpose: traffic-control scheduler/qdisc UAPI: generic stats, handles, rate specs, and many qdisc-specific option structures and netlink attribute enums.
- Important symbols/config: `struct tc_stats`, `struct tc_ratespec`, handle macros (`TC_H_*`), qdisc configs like `tc_tbf_qopt`, `tc_sfq_qopt_v1`, `tc_red_qopt`, `tc_htb_opt`, `tc_netem_qopt`, `tc_mqprio_qopt`, `tc_etf_qopt`, and many `TCA_*` namespaces.
- Dependencies: includes `<linux/types.h>` only, but serves as a dependency for classifier/action UAPIs.
- Integration role: provides the scheduler-side data model that tc classifiers/actions plug into. `pkt_cls.h` includes it directly.
- Risks: mixed units across structs are easy to misuse (`bytes`, `packets`, `usec`, `nsec`, fixed-point probabilities). Handle major/minor packing is ABI-visible.
- Study notes: although broad, this header mostly acts as shared tc vocabulary for bpftool’s mirrored UAPI surface rather than implementing local logic.
