# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-msr-resv.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-msr-resv.c`
Purpose: checks that sigreturn rejects reserved MSR TM bit combinations (both transactional and suspended bits set). The SIGUSR1 handler self-links `uc_link`, sets all TM bits in MSR, and expects SIGSEGV on return. Integration role: validates kernel sanitization of TM-related MSR state in signal frames. Risks/study notes: architecture split between 64-bit and 32-bit MSR access is handled with preprocessor branches.
