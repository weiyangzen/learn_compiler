# Research: sources/bpf-next/arch/s390/include/asm/Kbuild

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/Kbuild`
Purpose/role: arch header build manifest for generated and generic include files. It tells kbuild which s390 headers are produced during the build (`dis-defs.h`, `facility-defs.h`, `syscall_table.h`, `unistd_nr.h`) and which headers are satisfied by generic implementations.

Integration/study notes: this file matters for ABI-visible generated constants and instruction metadata consumers such as disassembly and facility probing. Risk is mostly build-time: stale generated headers or wrong generic-vs-arch selection will ripple through many low-level headers.
