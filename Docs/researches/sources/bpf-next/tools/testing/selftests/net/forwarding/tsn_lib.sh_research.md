# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tsn_lib.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tsn_lib.sh`
Purpose: helper library for TSN/PTP-based tests, especially `tc_taprio.sh`.

Important symbols/configuration: capability gates via `REQUIRE_ISOCHRON` and `REQUIRE_LINUXPTP`; process helpers manage `phc2sys` and `ptp4l` with dynamic global variable names per interface set. `isochron_do()` orchestrates sender/receiver setup, optional VLAN or L4 mode, CPU pinning, TXTIME parameters, and stats capture; `taprio_wait_for_admin()` delegates to an external tc-testing helper script.

Dependencies: external tools `isochron`, `phc2sys`, `ptp4l`, `phc_ctl`, Python-compatible reporting workflows, and assorted harness helpers like `master_name_get`.

Integration role: centralizes all time-sync and scheduled-traffic mechanics so TSN tests stay focused on qdisc behavior.

Risks/study notes: this file mutates CPU frequency governor and scaling min frequency for timing stability, so cleanup paths are important; dynamic globals (`ptp4l_log_*`, `isochron_pid_*`) make debugging easier but also couple callers to naming conventions.
