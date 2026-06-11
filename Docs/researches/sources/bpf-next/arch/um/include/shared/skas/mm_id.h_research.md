# Research: sources/bpf-next/arch/um/include/shared/skas/mm_id.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/skas/mm_id.h`
- Purpose: SKAS address-space identity structure and turnstile API.
- Important symbols: `struct mm_id`, `STUB_MAX_FDS`, `enter_turnstile()`, `exit_turnstile()`, `notify_mm_kill()`.
- Dependencies/integration: SKAS memory-management and syscall-stub code.
- Risks/study notes: seccomp mode extends the structure with syscall socket/FD mapping state.
