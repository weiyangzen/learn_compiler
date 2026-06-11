# Research: sources/bpf-next/arch/loongarch/include/asm/exception.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/exception.h`
Declares exception vectors, C handlers, and IRQ/fault entry points. It covers architectural traps (`do_ade`, `do_fpu`, `do_lsx`, `do_syscall`, etc.), raw assembly handlers (`handle_*`), page fault handling, and the exported `exception_table`. This is a central contract between assembly entry and C exception code; study it with `branch.h`, `extable.h`, and `fpu.h`.
