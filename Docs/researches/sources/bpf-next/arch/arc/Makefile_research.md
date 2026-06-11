# Research: sources/bpf-next/arch/arc/Makefile

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/Makefile`
ARC arch build flags and object layout. It chooses cross toolchain prefixes, derives `-mcpu` from ISA unless overridden by `CONFIG_ARC_TUNE_MCPU`, injects `current.h` and `-ffixed-gp` for `CONFIG_ARC_CURR_IN_REG`, configures ISA-specific codegen (`-mlock`, unaligned access, LL64, div/rem), unwind-table flags, disables small-data, sets endian flags, and defines boot image targets. Integration role is compiler/ABI policy; risk is high because these flags must match ABI/runtime assumptions in assembly and headers.
