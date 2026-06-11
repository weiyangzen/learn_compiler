# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_taprio.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_taprio.sh`
Purpose: advanced TSN/TAPRIO selftest combining PTP synchronization, ETF/TXTIME scheduling, gate control lists, max-SDU enforcement, and clock-jump resilience.

Important symbols/configuration: relies on `tsn_lib.sh`; `taprio_replace()` installs a two-entry gate schedule with `flags 0x2`, `base-time 0`, and gate masks derived from `STREAM_PRIO_*`; `run_test()` uses `isochron` to send timestamped frames and checks both packet reception count and median end-to-end delay against expected gate behavior. `probe_path_delay()` empirically measures path delay before taprio tests.

Dependencies: `tc_common.sh`, `lib.sh`, `tsn_lib.sh`, external `python3`, `isochron`, `linuxptp` tools, taprio offload support.

Integration role: end-to-end validation of hardware-assisted time-aware shaping rather than simple parser/action behavior.

Risks/study notes: this script is timing-sensitive and offload-only; clock jumps are deliberate fault injections, and many tunables (`CYCLE_TIME_NS`, `FUDGE_FACTOR`, `SHIFT_TIME_NS`) are chosen conservatively to tolerate kernel overhead.
