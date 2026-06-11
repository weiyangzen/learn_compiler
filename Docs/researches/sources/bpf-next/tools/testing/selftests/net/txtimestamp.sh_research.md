# Research: sources/bpf-next/tools/testing/selftests/net/txtimestamp.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/txtimestamp.sh`
- Purpose: shell wrapper that shapes loopback timing with `netem`/IFB and runs `txtimestamp` across protocol and API combinations.
- Important symbols/config: `setup`, `run_test_v4v6`, `run_test_tcpudpraw`, `run_test_all`; hardcodes `-v 10000 -V 60000 -t 8000 -S 80000`.
- Dependencies/integration: `tc`, `modprobe ifb`, `ip`, `./txtimestamp`, and `./in_netns.sh` to isolate qdisc changes.
- Risks/study notes: no explicit teardown here, so correctness depends on netns wrapper isolation; the delay model is encoded in comments and constants, so any qdisc behavior change can invalidate expectations.
