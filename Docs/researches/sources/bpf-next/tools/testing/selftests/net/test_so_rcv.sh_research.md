# Research: sources/bpf-next/tools/testing/selftests/net/test_so_rcv.sh

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_so_rcv.sh`
- Purpose: wrapper script that validates ancillary receive metadata handling for `SO_RCVPRIORITY` and `SO_RCVMARK` over IPv4 and IPv6.
- Important configuration: tests map to listener/sender args `-P 2` and `-M 3`; uses loopback hosts `127.0.0.1` and `::1` on port `1234`.
- Flow: creates one namespace, launches `./so_rcv_listener`, sends one message via `./cmsg_sender`, waits for listener exit, and counts total/failed tests.
- Dependencies: `lib.sh` for `setup_ns`/`cleanup_ns`, compiled helper binaries `so_rcv_listener` and `cmsg_sender`, and kselftest exit codes `KSFT_FAIL` / `KSFT_PASS`.
- Integration role: shell harness only; correctness is delegated to the helper binaries’ exit codes.
- Risks/study notes: uses a fixed `sleep 0.5` for listener readiness; if sender fails, the listener is killed and that case counts as failed without deeper diagnostics.
