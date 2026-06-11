# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/wild_bctr.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/wild_bctr.c`
Validates register preservation and signal context when branching via CTR to an invalid address: it poisons GPRs 15–29, calls a bad function pointer (`BAD_NIP`/AIX descriptor variant), captures `pt_regs` in `SIGSEGV` or `SIGUSR2`, and confirms `nip` plus poisoned registers survive. Dependencies are PowerPC signal frames, optional `_CALL_AIXDESC`, and inline asm register setup; key risk is reliance on exact branch-fault and signal-save semantics.
