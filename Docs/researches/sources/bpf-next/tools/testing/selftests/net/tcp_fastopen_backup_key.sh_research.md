# Research: sources/bpf-next/tools/testing/selftests/net/tcp_fastopen_backup_key.sh

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_fastopen_backup_key.sh`
- Purpose: namespace wrapper around `tcp_fastopen_backup_key` that runs IPv4/IPv6, procfs/sockopt, and rotation/non-rotation variants while checking kernel TFO failure stats.
- Important configuration: creates one netns with loopback up and `net.ipv4.tcp_fastopen=3`; flushes `ip tcp_metrics` before each run so stale cookies do not contaminate later cases.
- Flow: `do_test()` runs the binary inside the namespace, then reads `TcpExtTCPFastOpenPassiveFail` via `nstat -az`; the script executes 16 combinations (`-4/-6`, `-s`, `-r`, `-sr`) multiple times.
- Dependencies: requires the compiled `./tcp_fastopen_backup_key`, `ip`, `nstat`, and namespace support.
- Integration role: supplies the actual pass/fail criterion absent from the C binary: passive TFO failures must remain zero.
- Risks/study notes: the binary prints its own PASS but the authoritative check is the post-run counter; repeated runs are intentional to catch stale-cookie/key-rotation regressions.
