# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-hpc.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-hpc.c`
- Purpose: early mapping and initialization of the HPC3 and IOC/INT ASICs.
- Key symbols: exported globals `hpc3c0`, `hpc3c1`, `sgioc`, writable shadow bytes `sgi_ioc_reset`, `sgi_ioc_write`, `sgihpc_init()`.
- Dependencies/integration: ioremaps both HPC3 chips, derives `sgioc` and `sgint`, identifies FullHouse vs Guiness, sets `system_type`, and programs initial IOC reset/write registers.
- Risks/study notes: the file assumes `ioremap` “can’t fail” and does not check return values. Many later IP22 files depend on these globals being initialized first.
