# Research: sources/bpf-next/arch/parisc/boot/compressed/head.S

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/boot/compressed/head.S`
Early decompressor entrypoint: clears/records the wide-mode PSW bit, zeros `sr4`-`sr7`, clears BSS, initializes `%dp`, preserves `palo` arguments, calls `decompress_kernel`, then tail-returns into the decompressed kernel entry. It depends on `sizes.h`, `assembly.h`, page/PSW/PDC headers, and the `palo` boot ABI; risks are all early-boot ones: BSS bounds, GP setup, stack placement, and 32/64-bit PSW transitions must remain exact.
