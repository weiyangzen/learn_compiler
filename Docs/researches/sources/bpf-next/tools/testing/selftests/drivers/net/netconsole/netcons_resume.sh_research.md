# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_resume.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_resume.sh`
- Purpose: verifies cmdline-configured netconsole targets disable when their interface disappears and automatically re-enable when it returns.
- Important symbols/config: `BINDMODE` loop over `ifname` and `mac`, saved source/destination MACs, explicit configfs exposure of `cmdline0`.
- Integration role: removes `netdevsim` to force target deactivation, recreates network state, restores MACs, waits for configfs `enabled/disabled` state transitions, then validates message delivery.
- Dependencies: `lib_netcons.sh`, `netdevsim`, `netconsole`, configfs, `socat`.
- Risks: target resumption by MAC requires device rename trick; relies on specific cmdline target naming (`cmdline0`); cleanup unloads `netconsole`.
- Study notes: valuable for lifecycle semantics of persisted targets, not just transmit correctness.
