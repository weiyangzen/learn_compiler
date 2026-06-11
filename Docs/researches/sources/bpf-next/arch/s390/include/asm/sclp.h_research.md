# Research: sources/bpf-next/arch/s390/include/asm/sclp.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/sclp.h`
Large SCLP interface header defining buffer sizes, capability/state structs (`sclp_info`, `sclp_core_info`, SCCB/event-buffer layouts), and the early/normal SCLP function surface. Dependencies include `linux/uio.h`, `asm/chpid.h`, and `asm/cpu.h`; integration spans early boot discovery, console output, CPU/core/chp/AP/PCI management, and HSA access, with packed bitfields and fixed-size SCCB layouts making ABI correctness the main study point.
