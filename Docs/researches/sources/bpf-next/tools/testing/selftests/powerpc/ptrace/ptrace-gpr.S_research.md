# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-gpr.S

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-gpr.S`
Purpose: assembly helper that loads child GPR/FPR state from caller-provided buffers, waits for the parent, then stores registers back for validation. Important symbols/config: `gpr_child_loop`, `PUSH_BASIC_STACK/POP_BASIC_STACK`, `OP_REGS`, `PPC_LL/PPC_STL`, and explicit save/restore of non-volatile GPRs. Integration role: controlled register-state fixture for the GPR/FPR ptrace test. Risks/study notes: assumes imported `basic_asm.h` stack/layout macros match the calling convention and buffer layout used by the C test.
