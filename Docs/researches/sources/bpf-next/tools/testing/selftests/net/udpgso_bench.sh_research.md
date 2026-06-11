# Research: sources/bpf-next/tools/testing/selftests/net/udpgso_bench.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/udpgso_bench.sh`
- Purpose: kselftest-style benchmark/test wrapper for `udpgso_bench_rx` and `udpgso_bench_tx` on loopback.
- Important symbols/config: pass/skip/fail accounting helpers, `run_one`, `run_udp`, `run_tcp`, `run_all`; covers sendmmsg, GSO, zerocopy, timestamps, and audits.
- Dependencies/integration: `ss` for readiness, `in_netns.sh` for isolation, bench binaries as subprocesses.
- Risks/study notes: readiness detection is string-match based on `ss` output; TCP zerocopy audit is commented out as intermittently failing, which signals known instability.
