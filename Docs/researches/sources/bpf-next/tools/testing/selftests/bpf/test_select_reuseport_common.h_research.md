# Research: sources/bpf-next/tools/testing/selftests/bpf/test_select_reuseport_common.h

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_select_reuseport_common.h`
- Purpose: small shared ABI header for reuseport-related tests/programs.
- Important symbols/config:
  - `enum result` enumerates pass/drop outcome buckets.
  - `struct cmd` carries `reuseport_index` and `pass_on_failure`.
  - `struct data_check` packs packet metadata fields and trailing payload metadata (`len`, `hash`); `equal_check_end[0]` is a zero-length marker used as a layout boundary.
- Dependencies: only `<linux/types.h>`.
- Integration role: shared layout contract between userspace tests and BPF programs for reuseport selection validation.
- Risks:
  - Binary layout is implicit ABI; field order and widths must stay stable.
  - Zero-length array usage is compiler-specific GNU C style.
- Study notes: the header is purely structural; behavior must be inferred from consumers, not from this file alone.
