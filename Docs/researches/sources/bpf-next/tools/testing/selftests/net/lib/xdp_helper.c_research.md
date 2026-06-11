# Research: sources/bpf-next/tools/testing/selftests/net/lib/xdp_helper.c

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/xdp_helper.c`
Tiny AF_XDP userspace helper that allocates UMEM, configures fill/completion/RX rings, binds an XDP socket to an interface/queue, and then idles until a ksft shutdown signal arrives. Important configuration is CLI parsing of `ifindex`, `queue_id`, and optional `-z` zerocopy; `ksft_ready()`/`ksft_wait()` make it embeddable in other tests. Dependencies are AF_XDP kernel support, `mmap`, XDP socket setsockopts, and `ksft.h`; integration role is proving that queue metadata and XSK setup paths work. Risks: almost no setsockopt return-value checking, so earlier configuration failures can collapse into bind failures; AF_XDP unsupported kernels are signaled specially via exit `-1`. Study note: there is a deliberate “probe mode” when both positional args are `-`.
