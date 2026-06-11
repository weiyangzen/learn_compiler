# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_rtp.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_rtp.h`
- Purpose: public RTP DSL: rule/action macros plus processing APIs.
- Important symbols: `XE_RTP_RULES`, `XE_RTP_ACTIONS`, `XE_RTP_ACTION_{WR,SET,CLR,FIELD_SET,WHITELIST}`, `XE_RTP_PROCESS_CTX_INITIALIZER`.
- Integration role: makes register-policy tables compact and mostly declarative.
- Risks/study notes: macros hide substantial structure initialization; understanding expansion is important when debugging table mismatches.
