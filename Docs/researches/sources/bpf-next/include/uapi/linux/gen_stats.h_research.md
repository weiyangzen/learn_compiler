# Research: sources/bpf-next/include/uapi/linux/gen_stats.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/gen_stats.h`
Purpose: UAPI definitions for generic traffic-control statistics objects exported over netlink.
Important symbols: `TCA_STATS_*` enumerates attribute IDs; `gnet_stats_basic`, `gnet_stats_rate_est`, `gnet_stats_rate_est64`, `gnet_stats_queue`, and `gnet_estimator` define fixed ABI payloads for byte/packet counts, queue metrics, and estimator config.
Dependencies/integration: Includes only `<linux/types.h>` and is intended to be embedded in rtnetlink/tc message attributes elsewhere.
Risks/study notes: `gnet_stats_basic` mixes `__u64` and `__u32`, so alignment/packing matters for userspace parsers; both 32-bit and 64-bit rate estimator variants exist, implying compatibility pressure around counter width.
