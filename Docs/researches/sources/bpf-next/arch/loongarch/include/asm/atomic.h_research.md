# Research: sources/bpf-next/arch/loongarch/include/asm/atomic.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/atomic.h`
Top-level selector between AMO and LLSC atomics plus a few non-generated helpers. It includes `atomic-amo.h` or `atomic-llsc.h`, defines size-dependent instruction mnemonics (`__LL`, `__SC`, `__AMADD`, etc.), and implements `arch_atomic*_fetch_add_unless` and `*_sub_if_positive`. Integration role is the arch atomic API surface; important risk is that these mixed helpers always use LL/SC sequences and depend on `__WEAK_LLSC_MB` for SMP semantics.
