# Research: sources/bpf-next/arch/sparc/include/uapi/asm/unistd.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/unistd.h`
Purpose: select generated syscall-number header for 32-bit or 64-bit SPARC and define arch feature bits. Important symbols/config: `__32bit_syscall_numbers__` logic, inclusion of `unistd_32.h`/`unistd_64.h`, and `KERN_FEATURE_MIXED_MODE_STACK`. Integration/risk/study: this is the root UAPI include for syscall numbers.
