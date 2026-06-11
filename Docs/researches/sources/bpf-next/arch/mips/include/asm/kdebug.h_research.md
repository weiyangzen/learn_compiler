# Research: sources/bpf-next/arch/mips/include/asm/kdebug.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/kdebug.h`
Minimal MIPS kdebug notifier header. Its only substantive content is `enum die_val`, which standardizes reason codes such as `DIE_OOPS`, `DIE_PAGE_FAULT`, `DIE_BREAK`, and uprobe/MSA/FPU variants. Dependency surface is tiny (`linux/notifier.h`), and its integration role is ABI-like: consumers share these numeric event categories across trap/debug paths. Study note: this file is vocabulary, not behavior.
