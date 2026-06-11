# Research: sources/bpf-next/arch/mips/sibyte/common/cfe.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sibyte/common/cfe.c`
- Purpose: main CFE firmware integration layer: boot ABI decoding, command-line import, memory enumeration, reboot/halt hooks, optional initrd handling, console handle setup, and SMP-op registration.
- Key symbols: `cfe_cons_handle`, `cfe_linux_exit()`, `cfe_linux_restart()`, `cfe_linux_halt()`, `prom_meminit()`, `initrd_setup()`, `prom_init()`, `prom_putchar()`.
- Dependencies/integration: parses several bootloader/CFE argument layouts, initializes the CFE API, reads `LINUX_CMDLINE`, enumerates RAM through `cfe_enummem()`, reserves initrd, and registers either `sb_smp_ops` or `bcm1480_smp_ops`.
- Risks/study notes: early failure paths spin forever because normal panic/reporting is not yet reliable. Memory enumeration intentionally trims 512 bytes from each region for prefetch safety, which is an implementation detail worth noticing.
