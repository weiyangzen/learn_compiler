# Research: sources/bpf-next/tools/testing/selftests/net/stress_reuseport_listen.sh

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/stress_reuseport_listen.sh`
- Purpose: shell harness for the reuseport stress binary.
- Important symbols/config: raises `ulimit -n` to `24100`, enables `net.ipv6.ip_nonlocal_bind=1` in a fresh namespace, then runs `./stress_reuseport_listen 300 80`.
- Dependencies/integration: sources `lib.sh` for `setup_ns`/`cleanup_ns`; assumes the compiled helper exists in the current directory and that the shell can raise its file-descriptor limit.
- Risks/study notes: this is environment-sensitive; failures may come from RLIMIT_NOFILE, missing binary build, or namespace/sysctl setup rather than kernel reuseport behavior itself.
