# Research: sources/bpf-next/tools/testing/selftests/powerpc/papr_sysparm/Makefile

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/papr_sysparm/Makefile`
Builds `papr_sysparm`, adds `$(KHDR_INCLUDES)` for kernel UAPI headers, and uses the common harness/util sources. Configuration matters because the test includes `<asm/papr-sysparm.h>` directly.
