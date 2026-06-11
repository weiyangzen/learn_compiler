# Research: sources/bpf-next/tools/testing/selftests/drivers/net/team/team_lib.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/team/team_lib.sh`
Purpose: shared helpers for team traffic-based tests, covering team setup, `iperf3` traffic generation, and `tcpdump`-based traffic observation. Important symbols: `setup_team()` reconfigures mode, membership, and addressing; `start_listening_and_sending()`/`stop_sending_and_listening()` manage long-lived `iperf3`; `did_interface_receive()` and `check_no_traffic()` inspect captured TCP traffic by destination/port. Dependencies: forwarding `lib.sh`, `teamnl`, `iperf3`, `tcpdump`, namespace globals established by callers. Integration role: foundational utility layer for multiple team scripts. Risks/study notes: global mutable state (`sender_pid`, `NS1`, `NS2`, `NS2_IP`) couples callers tightly to this library.
