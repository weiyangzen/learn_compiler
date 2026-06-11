# Research: sources/bpf-next/arch/parisc/include/asm/assembly.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/assembly.h`
Central PA-RISC assembly macro library: frame sizes, load/store aliases by word size, physical/virtual translation helpers, shift/extract/deposit safety wrappers, `load32`, `loadgp`, register-save/restore blocks, `virt_map`, and an exception-table emitter. It integrates into boot, trap, and low-level asm everywhere; study width-dependent macros carefully because many deliberately clobber fixed registers and encode PA1.1/PA2.0 quirks.
