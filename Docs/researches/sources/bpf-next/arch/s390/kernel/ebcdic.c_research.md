# Research: sources/bpf-next/arch/s390/kernel/ebcdic.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/ebcdic.c`
- Provides exported conversion tables between ASCII and EBCDIC code pages 037 and 500, plus EBCDIC upper/lower-case translation tables.
- This is static data rather than logic, but it is shared infrastructure for CP commands, certificate store naming, and other s390 firmware/z/VM interfaces that speak EBCDIC.
