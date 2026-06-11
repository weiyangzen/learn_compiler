# Research: sources/bpf-next/arch/alpha/kernel/osf_sys.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/osf_sys.c`
Purpose: compatibility layer for OSF/1/Digital UNIX syscalls, structure translations, ABI quirks, and legacy semantics.
Important symbols: many `SYSCALL_DEFINE*` entries including `osf_brk`, `osf_getdirentries`, `osf_mmap`, `osf_mount`, `osf_getsysinfo`, `osf_setsysinfo`, `osf_select`, `osf_wait4`, `alpha_pipe`, `sethae`; translation structs such as `osf_stat`, `osf_statfs`, `timeval32`, `rusage32`, `timex32`.
Dependencies/integration: bridges Linux VFS, mm, signal, time, UTS, and FP-control internals to OSF ABI expectations; touches Alpha-specific thread/FPU state and syscall return registers.
Risks/study notes: large surface with many ABI conversions and user-copy paths; comments explicitly note guesswork or partial support in several areas (`set_program_attributes`, property lists, mount translations), so behavioral mismatches are a real concern.
