# Research: sources/bpf-next/tools/testing/selftests/user_events/dyn_test.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/user_events/dyn_test.c`
Purpose: parser-consistency test between the dynamic_events text interface and the user_events ABI registration path. Important symbols: `parse_dyn()` writes specs to `/sys/kernel/tracing/dynamic_events`, `parse_abi()` registers via `DIAG_IOCSREG`, `parse()` requires both paths to agree, and `check_match()` verifies whether two event definitions should alias or conflict. Integration role: keeps the text parser and ioctl parser behavior aligned for type syntax and name/field matching. Risks/study notes: ABI parsing only accepts strings beginning with `"u:"`; this intentionally narrows the comparison to user-event syntax.
