# Research: sources/bpf-next/arch/x86/include/asm/pc-conf-reg.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pc-conf-reg.h`
Defines low-level indexed config-port access at `0x22/0x23`, including `pc_conf_get()` and `pc_conf_set()`, and exposes `pc_conf_lock`. Depends on raw I/O (`outb`, `inb`) and spinlock types. Integration role: shared hardware access primitive for MP-spec/Cyrix/chipset configuration registers. Risk: helpers themselves do not lock; callers must serialize using `pc_conf_lock` when concurrent access is possible.
