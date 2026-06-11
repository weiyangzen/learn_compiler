# Research: sources/binutils-gdb/bfd/cpu-avr.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-avr.c`
Purpose: describes AVR machine variants and a nontrivial compatibility policy. Important symbols: `bfd_avr_arch`, `arch_info_struct[]`, and `compatible`, which special-cases `avr6` incompatibility and specific pairings like `avr2`/`avr25`, `avr3`/`avr31`/`avr35`, `avr5`/`avr51`. Dependencies/integration: standard BFD arch registration used by AVR backends. Risks/study notes: compatibility is ABI-sensitive, not monotonic by machine number; the comments about GCC backward-compatibility forcing `addr_bits=22` are worth tracing when debugging address-size oddities.
