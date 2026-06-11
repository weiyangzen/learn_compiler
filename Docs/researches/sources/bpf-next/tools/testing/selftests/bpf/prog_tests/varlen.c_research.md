# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/varlen.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/varlen.c`
- Purpose: validates variable-length payload copying/reporting done by the paired BPF program, including BSS-backed and data-backed payload outputs and a bad-read path.
- Important symbols/config: `CHECK_VAL` wraps numeric assertions; the test seeds `bss->buf_in1/2`, toggles `bss->capture`, and verifies `payload{1..4}_len{1,2}`, `total{1..4}`, and payload byte layout against `"Hello, \0World!\0"`.
- Dependencies/integration: depends entirely on `test_varlen.skel.h` exposing BSS/data sections with fixed field names; trigger mechanism is just writing shared memory and sleeping briefly.
- Risks/study notes: the test assumes the BPF side will react within `usleep(1)` and that payload buffers preserve embedded NULs; `payload_bad` checks specifically encode partial-copy/`-EFAULT` behavior.
