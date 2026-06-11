# Research: sources/bpf-next/arch/riscv/include/asm/string.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/string.h`
Arch overrides for memcpy/memset/memmove and, when KASAN generic/tags are absent, common string ops. Under KASAN it remaps plain names to `__mem*` variants for unsanitized internal use and disables FORTIFY via `__NO_FORTIFY`. Integration role is optimized libc-style primitives plus sanitizer interop; risk is macro remapping side effects.
