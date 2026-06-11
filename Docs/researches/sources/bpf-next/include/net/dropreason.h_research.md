# Research: sources/bpf-next/include/net/dropreason.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dropreason.h`
Purpose: registry and subsystem namespace for drop-reason lists. Important symbols: `enum skb_drop_reason_subsys`, `struct drop_reason_list`, global RCU array `drop_reasons_by_subsys`, and register/unregister functions. Dependencies/integration: lets subsystems publish string tables for extended drop reasons under a stable subsystem tag. Risks/study notes: access is explicitly RCU-protected because registrations are dynamic.
