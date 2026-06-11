# Research: sources/binutils-gdb/bfd/hosts/vaxbsd.h

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hosts/vaxbsd.h`
- Purpose: VAX BSD host configuration for traditional a.out/core behavior.
- Important symbols/configuration: `NO_CORE_COMMAND`, `HOST_PAGE_SIZE=1024`, `HOST_MACHINE_ARCH=bfd_arch_vax`, `HOST_TEXT_START_ADDR=0`, stack end computed as `0x80000000 - (UPAGES * NBPG)`, `HOST_BIG_ENDIAN_P` undefined.
- Dependencies: external definitions of `UPAGES`, `NBPG`, and the generic host-macro consumer.
- Integration role: captures VAX-specific paging and endianness assumptions for shared a.out/core code.
- Risks: page size intentionally differs from `NBPG` because of clustering; consumers must not conflate them.
- Study notes: this is one of the few host headers explicitly overriding endianness-related defaults.
