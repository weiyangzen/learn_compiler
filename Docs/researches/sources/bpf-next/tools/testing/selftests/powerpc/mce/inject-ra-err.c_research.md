# Research: sources/bpf-next/tools/testing/selftests/powerpc/mce/inject-ra-err.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mce/inject-ra-err.c`
Tests recovery from a VAS/NX real-address fault by opening `/dev/crypto/nx-gzip`, issuing `VAS_TX_WIN_OPEN`, mmaping the paste area, then deliberately storing through it and expecting `SIGBUS`; the handler advances `regs->nip` to skip the faulting store. Dependencies are `vas-api.h`, PowerPC `ucontext` register layout, and `utils.h`; risk is strong platform specificity and deliberate signal-frame mutation.
