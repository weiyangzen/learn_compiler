# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/core-pkey.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/core-pkey.c`
Purpose: verifies AMR/IAMR/UAMOR pkey register state is written into core dumps via the `NT_PPC_PKEY` note. Important symbols/config: shared-memory `shared_info`, `increase_core_file_limit()`, child pkey manipulation and crash, core-file discovery via `core_pattern`, and ELF note parsing in `check_core_file()`. Integration role: cross-checks ptrace/core-dump exposure of pkey state, not just live ptrace behavior. Risks/study notes: mutates `/proc/sys/kernel/core_pattern`, assumes ELF64 PPC64 core layout, and depends on sufficient privilege to adjust core settings.
