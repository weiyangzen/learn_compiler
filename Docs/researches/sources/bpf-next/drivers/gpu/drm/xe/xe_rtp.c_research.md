# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_rtp.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_rtp.c`
- Purpose: generic RTP (register table processing) engine that matches rules against device/GT/engine context and applies actions into save/restore tables.
- Important symbols: `rule_matches()`, `xe_rtp_process_to_sr()`, `xe_rtp_process()`, context helpers, and common predicate helpers like `xe_rtp_match_even_instance()`.
- Dependencies/integration: feeds `xe_reg_sr`, powers whitelist/workaround tables, and understands platform/IP/stepping/media/engine-class matching.
- Risks: OR-rule semantics are nontrivial; authors must understand AND groups separated by `XE_RTP_MATCH_OR`. VF processing can be skipped globally with `process_in_vf`.
- Study notes: this is table infrastructure, not policy; actual policies live in files like `xe_reg_whitelist.c`.
