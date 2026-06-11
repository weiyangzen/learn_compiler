# Research: sources/bpf-next/arch/s390/include/asm/msi.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/msi.h`
Defines `arch_is_isolated_msi()` as always true, with a comment explaining this is a workaround because s390 does not use `irq_domain` in the normal way. The note explicitly says isolation is weaker than ARM/x86 because userspace can trigger MSI for kernel devices within the same GISA. Study focus is on that security/isolation caveat, not on API complexity.
