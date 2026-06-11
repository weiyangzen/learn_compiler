# Research: sources/bpf-next/tools/testing/selftests/drivers/net/team/teamd_activebackup.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/team/teamd_activebackup.sh`
Purpose: validates `teamd` active-backup runner behavior by forcing active port changes and confirming traffic migrates accordingly. Important symbols: `teamd_config_create()` writes minimal JSON configs; `environment_create()` launches `teamd` in two namespaces and records PIDs; `set_active_port()` uses `teamdctl`; `teamd_test_active_backup()` observes traffic before and after active-port switches. Dependencies: `team_lib.sh`, `teamd`, `teamdctl`, `iperf3`, `tcpdump`, namespace helpers. Integration role: user-space daemon integration test, distinct from direct `teamnl` configuration coverage. Risks/study notes: PID discovery uses `pgrep -f` on config paths, which can be brittle if multiple matching processes exist.
