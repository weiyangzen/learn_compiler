# Research: sources/bpf-next/tools/testing/selftests/net/tcp_mmap.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_mmap.c`
- Purpose: large reference/selftest for TCP receive-side `mmap()`/`TCP_ZEROCOPY_RECEIVE`, optional sender `SO_ZEROCOPY`, throughput measurement, and optional integrity/hash verification.
- Important symbols/config: `FILE_SZ = 1ULL << 35`; runtime knobs include `-s` server mode, `-z` zero-copy, `-M` `TCP_MAXSEG`, `-C` chunk size, `-a` mapping alignment, `-P` pacing, `-i` SHA-256 integrity, and buffer sizes via `-r/-w`.
- Receive path: `child_thread()` optionally maps receive pages from the socket, repeatedly calls `getsockopt(TCP_ZEROCOPY_RECEIVE)`, handles `recv_skip_hint` fallbacks via `read()`, optionally hashes/XORs payload, and reports throughput plus CPU usage; non-zero-copy mode just reads into a large anonymous mapping.
- Memory/layout helpers: `mmap_large_buffer()` prefers `MAP_HUGETLB` and falls back to populated anonymous memory; `default_huge_page_size()` derives hugepage alignment from `/proc/meminfo`.
- Send path: client mode streams up to `FILE_SZ`, optionally randomizes and hashes content, and appends the SHA-256 digest for receiver verification; server mode listens and spawns detached receiver threads.
- Risks/study notes: heavily performance-oriented and environment-sensitive; comments note loopback-specific MSS/MTU tuning and that sender `MSG_ZEROCOPY` on loopback still copies; includes OpenSSL dependency (`EVP_*`, `SHA256_DIGEST_LENGTH`) and Linux-specific `struct tcp_zerocopy_receive`.
