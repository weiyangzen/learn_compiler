# Research: sources/bpf-next/tools/testing/selftests/drivers/net/team/refleak.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/team/refleak.sh`
Purpose: checks for reference leaks when a team enslaved dummy device is moved to another namespace and deleted. Important symbols: simple two-namespace setup, `dummy1` attached to `team1`, moved to `ns2`, then deleted. Dependencies: `net/lib.sh` namespace helpers. Integration role: minimal reproducer for a specific lifetime/reference-count bug. Risks/study notes: like other regressions here, pass condition is largely “no failure during setup/delete”.
