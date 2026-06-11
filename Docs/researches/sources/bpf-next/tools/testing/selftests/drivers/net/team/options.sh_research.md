# Research: sources/bpf-next/tools/testing/selftests/drivers/net/team/options.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/team/options.sh`
Purpose: exercises `teamnl` get/set option behavior, bad-option rejection, and implicit coupling between `enabled`, `rx_enabled`, and `tx_enabled`. Important symbols: `team_test_option()` toggles values and verifies round-trip reads, optionally on a member port; `team_test_get_option_fails()` checks unknown options; implicit-change tests ensure derived booleans track combined state. Dependencies: private-netns wrapper `in_netns.sh`, `net/lib.sh`, `teamnl`, dummy/team devices. Integration role: API-level validation of team driver netlink option semantics. Risks/study notes: tests assume string-valued `teamnl` output exactly matches the set value.
