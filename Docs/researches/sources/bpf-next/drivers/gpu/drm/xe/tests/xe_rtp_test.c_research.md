# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_rtp_test.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_rtp_test.c`
- Purpose: KUnit coverage for RTP rule matching and RTP-to-register-save/restore translation/coalescing.
- Important symbols: synthetic register constants, `rtp_to_sr_cases[]`, `rtp_cases[]`, match functions, `xe_rtp_process_to_sr_tests()`, `xe_rtp_process_tests()`.
- Dependencies: fake device init, `xe_reg_sr`, `xe_rtp`, `XE_RTP_RULES/ACTIONS` macros, xarray-based SR storage.
- Integration role: codifies semantics of rule evaluation, `OR` handling, coalescing by register, conflict detection, and active-tracking.
- Risks: very coupled to RTP DSL semantics; if macro grammar or coalescing policy changes, test cases need coordinated updates.
- Study notes: the “to SR” cases are especially valuable because they document what conflicts are dropped vs merged.
