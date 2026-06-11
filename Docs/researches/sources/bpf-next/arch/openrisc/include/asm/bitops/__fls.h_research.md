# Research: sources/bpf-next/arch/openrisc/include/asm/bitops/__fls.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/bitops/__fls.h`
Purpose: arch `__fls()` implementation when `l.fl1` exists. It mirrors `__ffs.h`, returning `ret - 1` or falling back generically. Integration role: fast highest-set-bit primitive.
