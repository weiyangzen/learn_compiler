# Research: sources/bpf-next/tools/testing/selftests/bpf/test_tcpnotify_user.c

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_tcpnotify_user.c`
- Purpose: userspace driver for a TCP retransmit notification test using a cgroup sockops BPF program and perf-buffer callbacks.
- Important symbols/config:
  - `dummyfn()` validates the `tcp_notifier` payload bytes `de ad be ef` and increments `rx_callbacks`.
  - `tcp_notifier_poller()` loops on `perf_buffer__poll()`.
  - `verify_result()` compares map-reported `ncalls` with received callback count.
  - `main()` loads `test_tcpnotify_kern.bpf.o`, attaches to a cgroup, creates a perf buffer, injects packet loss with `iptables`, runs `nc`, reads `global_map`, waits, and compares counts.
- Dependencies:
  - libbpf object/map/perf-buffer APIs.
  - `cgroup_helpers.h`.
  - External tools invoked through `system()`: `iptables`, `nc`.
- Integration role: end-to-end user/kernel validation that the BPF sockops program both updates counters and emits perf events during retransmit conditions.
- Risks:
  - Depends on external commands and firewall state; failures may be environmental rather than code regressions.
  - Uses a sleep-based wait (`sleep(10)`) instead of event-based completion.
  - Error cleanup is partial: object/program handles are not explicitly closed here.
- Study notes:
  - This file is a good example of the older libbpf object API plus perf-buffer polling with a dedicated pthread.
