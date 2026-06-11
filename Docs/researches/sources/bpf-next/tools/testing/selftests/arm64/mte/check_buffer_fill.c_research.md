# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/check_buffer_fill.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_buffer_fill.c`
- Purpose: verifies MTE behavior for byte-wise and block-wise buffer writes/copies, including underflow/overflow behavior across sync/async/no-fault modes and initial tag state.
- Important symbols/config: `sizes[]`, `check_buffer_by_byte`, `check_buffer_underflow_by_byte`, `check_buffer_overflow_by_byte`, `check_buffer_by_block`, `check_memory_initial_tags`.
- Dependencies: heavy use of `mte_common_util.h` helpers for allocation, tagging, mode switching, fault capture; `mte_def.h`; `kselftest`.
- Integration role: broad data-path correctness suite for tagged-memory accesses and memory APIs like `memcpy`.
- Risks/study notes: behavior expectations differ carefully between sync and async faults; this file is a good map of intended kernel/userspace semantics, but it relies on global fault context side effects from helper code not shown here.
