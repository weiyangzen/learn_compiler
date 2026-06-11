# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-pkey.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-pkey.c`
Purpose: live ptrace test for reading AMR/IAMR/UAMOR and for validating which writes are accepted or rejected. Important symbols/config: `shared_info` with expected/invalid register images, child pkey allocation and AMR writes, parent `ptrace_read_regs()/ptrace_write_regs()` against `NT_PPC_PKEY`, and semaphore-based sync from `child.h`. Integration role: complements `core-pkey.c` by checking live ptrace access control. Risks/study notes: IAMR/UAMOR writes are expected to fail even if values are valid, so this is checking policy as much as mechanism.
