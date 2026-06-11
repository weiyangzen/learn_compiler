# Research: sources/bpf-next/include/net/fq.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/fq.h`
- Purpose: generic fair-queuing state containers used by networking subsystems implementing DRR-style per-flow scheduling.
- Important symbols: `struct fq_flow` stores one queue plus backlog/deficit; `struct fq_tin` groups flows into a logical class with `new_flows`/`old_flows`; `struct fq` owns global flow table, bitmap, limits, and accounting.
- Dependencies/integration: pure infrastructure header; behavior is supplied via callback typedefs for dequeue, free, and filter operations.
- Risks/study notes: collision handling is explicit through `default_flow`; memory and packet limits are tracked separately, so callers need to understand both drop triggers.
