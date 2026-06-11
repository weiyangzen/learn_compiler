# Research: sources/bpf-next/tools/testing/selftests/net/proc_net_pktgen.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/proc_net_pktgen.c`
- Purpose and role: kselftest-harness coverage for `/proc/net/pktgen` command parsing and basic control semantics, not packet generation throughput.
- Important symbols and dependencies: fixture opens `pgctrl`, `kpktgend_0`, and dynamically registers `lo@0`; constants enumerate valid/invalid control, thread, and device commands; tests assert exact `write()` lengths or `errno` (`EINVAL`, `E2BIG`, `EOPNOTSUPP`).
- Risks and study notes: tightly coupled to pktgen procfs parser behavior and kernel config/module availability (`modprobe pktgen`). The interesting ABI surface is “what textual writes are accepted and how partial strings behave,” especially trailing-`'\0'` vs non-terminated command writes.
