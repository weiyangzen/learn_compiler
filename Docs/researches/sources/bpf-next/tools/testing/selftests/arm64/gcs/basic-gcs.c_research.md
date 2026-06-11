# Research: sources/bpf-next/tools/testing/selftests/arm64/gcs/basic-gcs.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/basic-gcs.c`
- Purpose: foundational GCS enablement and behavior smoke tests using nolibc-style direct syscalls.
- Important symbols/config: `gcs_set_status()`, `read_status()`, `map_guarded_stack()`, `test_fork()`, `test_vfork()`, `tests[]`; uses `PR_{GET,SET}_SHADOW_STACK_STATUS` and `__NR_map_shadow_stack`.
- Dependencies: `gcs-util.h`, HWCAP_GCS, `linux/prctl.h`, `asm/mman.h`, `kselftest`.
- Integration role: validates kernel GCS control plane and basic runtime semantics before more targeted tests.
- Risks/study notes: fixed `page_size = 65536` because nolibc lacks `sysconf`; the mode-setting helper explicitly zeroes unused syscall args because kernel validates them.
