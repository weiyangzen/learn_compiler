# Research: sources/bpf-next/tools/testing/selftests/net/cmsg_time.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/cmsg_time.sh`
- Purpose: checks TX timestamping and `SO_TXTIME` behavior exposed by `cmsg_sender`.
- Important symbols/configuration: dummy namespace, `fq` qdisc requirement, and `check_result()` with optional `xfail` handling; test matrix spans IPv4/IPv6 and UDP/ICMP/RAW protocols.
- Dependencies/integration: consumes textual output from `./cmsg_sender -t` and uses `wc`, `sed`, and `awk` to assert timestamp count, presence of `SCHED`/`SND`, and relative delay.
- Risks/study notes: heavily timing-dependent; the “relative” TXTIME check is explicitly allowed to xfail on slow machines via `KSFT_MACHINE_SLOW`.
