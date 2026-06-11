# Research: sources/bpf-next/arch/x86/platform/intel-quark/imr.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/intel-quark/imr.c`
Implements Intel Quark Isolated Memory Region management over IOSF-MBI: debugfs state dump, add/remove APIs, and boot-time cleanup/protection of the kernel text/rodata range. Key symbols are `struct imr_regs`, `imr_{read,write,is_enabled}`, `imr_add_range()`, `imr_remove_range()`, and `imr_fixup_memmap()`; dependencies are `iosf_mbi`, Quark CPU-ID matching, and `asm/imr.h` masks/constants. Visible risks include missing explicit bounds checks on IMR index use and overlap detection that checks only whether the requested range’s endpoints fall inside an existing IMR, not whether the new range completely covers an existing one.
