# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/usdt.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/usdt.c`
- Purpose: broad USDT test suite covering basic argument decoding, cookies, auto-attach, optimized attach sites, many inlined call sites/spec deduplication, SIB-addressing decoding on x86, and tracing into the external `urandom_read` binaries.
- Important symbols: `trigger_func()`, `subtest_basic_usdt()`, `subtest_optimized_attach()`, `subtest_multispec_usdt()`, `subtest_urandom_usdt()`, semaphore globals in `.probes`, and x86-specific `trigger_sib_spec()`.
- Dependencies: `test_usdt.skel.h`, `test_urandom_usdt.skel.h`, `../sdt.h`, local `urandom_read` and `liburandom_read.so`.
- Integration role: main end-to-end USDT attachment/decoding regression suite, including libbpf handling of multiple call sites and implicit semaphore-based enablement.
- Risks: heavily toolchain- and architecture-sensitive. Comments explicitly note different behavior on arm64/clang for multispec cases.
- Study notes: the most useful reading order is basic attach/cookies, then optimized attach, then multispec scaling/dedup behavior, then external-binary USDT coverage.
