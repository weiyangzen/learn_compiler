# Research: sources/bpf-next/arch/s390/include/asm/scsw.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/scsw.h`
Defines the command-mode, transport-mode, and EADM subchannel status word layouts plus many validity/accessor helpers that normalize mode-specific field access. It depends on CSS/CIO/DMA headers and is clearly central to channel-I/O status decoding; a notable visible risk is `#define SNS_CMD_REJECT SNS0_CMD_REJEC`, which appears to reference a misspelled macro name and would break users of that alias.
