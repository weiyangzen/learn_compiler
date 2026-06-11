# Research: sources/bcc/tools/compactsnoop.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/compactsnoop.py`
Purpose: trace memory compaction begin/end with latency, zone/node/order, mode, status, optional stack traces, and optional extended watermark/fragmentation fields.
Important symbols/config: `start` map keyed by `pid_tgid`; extended mode toggles misspelled macro `EXTNEDED_FIELDS` consistently; raw tracepoint `mm_compaction_suitable` seeds zone metadata, tracepoints `mm_compaction_begin/end` add timing and completion.
Dependencies/integration: architecture-specific `zone_idx_to_str` mapping is implemented in Python for `x86_64`, `ppc64le`, `aarch64`; optional kretprobe on `fragmentation_index` enriches events.
Risks/study notes: platform support is manually gated; extended field path relies on compaction control flow ordering and may miss manual compaction paths; zone index decoding is kernel-layout-sensitive.
