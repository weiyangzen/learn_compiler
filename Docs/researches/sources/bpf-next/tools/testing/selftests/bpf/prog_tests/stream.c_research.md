# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stream.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stream.c`
- Purpose: covers new BPF stream output support, including success/failure test suites, syscall-side stream reads, and fault-address reporting for arena faults.
- Important symbols: `test_stream_syscall()` exercises `bpf_prog_stream_read()` error handling and partial reads from `BPF_STREAM_STDOUT/STDERR`; `test_address()` validates emitted stderr contains a formatted fault address from BSS.
- Dependencies: `stream.skel.h`, `stream_fail.skel.h`, libbpf stream APIs, `sys/mman.h`.
- Integration role: both a verifier/runtime launcher via `RUN_TESTS` and an ABI test for the new userspace read API.
- Risks/study notes: arena fault-address checks are arch-limited to x86_64/aarch64; the syscall test assumes specific byte counts from the BPF program’s output stream.
