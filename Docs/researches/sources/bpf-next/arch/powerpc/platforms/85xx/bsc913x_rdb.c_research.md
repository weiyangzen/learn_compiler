# Research: sources/bpf-next/arch/powerpc/platforms/85xx/bsc913x_rdb.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/bsc913x_rdb.c`
- Purpose/role: machine definition for BSC9131 RDB with MPIC setup and common device publication.
- Key symbols/deps: `define_machine(bsc9131_rdb)`, `machine_device_initcall(bsc9131_rdb, mpc85xx_common_publish_devices)`, `udbg_progress`.
- Risks/study notes: even thinner than QDS variant; no PCI-primary or SMP setup here, so expected behavior depends on what generic code and DT provide.
