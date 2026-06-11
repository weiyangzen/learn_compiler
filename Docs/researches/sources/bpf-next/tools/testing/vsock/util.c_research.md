# Research: sources/bpf-next/tools/testing/vsock/util.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vsock/util.c`
- Purpose: shared utility layer for vsock tests: signal setup, address parsing, connect/accept wrappers, send/recv assertions, ioctl polling, test runner orchestration, hashing, iovec allocation, socket-option verifiers, and transport detection.
- Important symbols: `init_signals()`, `vsock_*` bind/connect/listen/accept helpers, `send_buf()/recv_buf()`, `run_tests()`, `skip_test()/pick_test()`, `alloc_test_iovec()/free_test_iovec()`, `setsockopt_*_check()`, `get_transports()`.
- Dependencies: timeout/control modules, epoll/ioctl/mmap/sysfs-like `/proc/kallsyms`, Linux vsock ABI, `struct test_case` from `util.h`.
- Integration role: this is the core harness layer underpinning every vsock functional test binary.
- Risks: many helpers terminate the process on failure, which simplifies tests but couples utility code tightly to standalone executables. `alloc_test_iovec()` uses pointer arithmetic on `void *`, relying on GNU C extensions.
- Study notes: `run_tests()` implements a strict peer barrier protocol over the control socket; `get_transports()` infers loaded transports by scanning kallsyms for known registration symbols.
