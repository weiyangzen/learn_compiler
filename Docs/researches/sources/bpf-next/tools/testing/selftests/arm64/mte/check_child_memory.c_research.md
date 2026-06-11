# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/check_child_memory.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_child_memory.c`
- Purpose: validates MTE tag inheritance and fault behavior across `fork()` for anonymous and file-backed mappings.
- Important symbols/config: `check_child_tag_inheritance`, `check_child_memory_mapping`, `check_child_file_mapping`, `UNDERFLOW`, `OVERFLOW`.
- Dependencies: `mte_common_util.h`, `mte_def.h`, fault handlers for `SIGSEGV` and `SIGBUS`.
- Integration role: child-process inheritance/copy-on-write coverage for tagged memory.
- Risks/study notes: bottom-half test invocations appear inconsistent: several “file memory” cases call `check_child_memory_mapping()` instead of `check_child_file_mapping()`, suggesting copy/paste mistakes in the plan wiring.
