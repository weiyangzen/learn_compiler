# Research: sources/bpf-next/tools/testing/selftests/sparc64/drivers/adi-test.c

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sparc64/drivers/adi-test.c`
Purpose: userspace selftest for sparc64’s privileged ADI driver, validating read/write/pread/pwrite/lseek behavior over physical-memory tag/version metadata exposed via `/dev/adi`. Important symbols: RAM-range parser over `/proc/iomem`, timing/stat helpers, `random_version()` from `%tick`, syscall wrappers `read_adi`/`pwrite_adi`/etc., and eight test cases over aligned/unaligned offsets and size patterns. Dependencies/integration: expects `/dev/adi`, sparc tick register, Linux kernel headers, and kselftest result reporting. Risks: strongly platform-specific; range parsing assumes up to five “System RAM” ranges, uses physical addresses derived from `/proc/iomem`, and returns negative errno-style values from helper layers. Study notes: the file is both functional testing and crude performance instrumentation.
