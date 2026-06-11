# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_basic.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_basic.c`
- Purpose: large regression suite for `SOCKMAP`/`SOCKHASH`, covering map updates, iterator-based copying, program attach/query/link-update semantics, skb verdict behavior, peek/FIONREAD semantics, Unix/vsock corner cases, copied-seq recovery, and mixed native/BPF data flow.
- Important symbols/configuration: `connected_socket_v4()` creates a connected TCP socket using `TCP_REPAIR`; helpers like `test_sockmap_update`, `test_sockmap_copy`, `test_sockmap_skb_verdict_*`, `test_sockmap_zc`, `test_sockmap_copied_seq`, and `test_sockmap_multi_channels` each target a specific regression surface.
- Dependencies: many generated skeletons, `sockmap_helpers.h`, iterator APIs, epoll/ioctl/zerocopy/TCP repair/TCP zerocopy receive, Unix/vsock socket helpers, and both skb and sk_msg attachment types.
- Integration role: this is the central userspace harness for a wide range of sockmap/sockhash kernel features and historical regressions.
- Risks: broad kernel feature coverage means high flake potential and high coupling to exact socket-stack internals; some helper functions use subtle protocol-specific expectations, especially around `FIONREAD`, `copied_seq`, and zero-copy.
- Study notes: it helps to read subtests in groups: map lifecycle, attach/query/link semantics, skb-verdict data-path behavior, exotic socket families, then recovery/regression cases.
