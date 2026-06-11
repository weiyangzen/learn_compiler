# Research: sources/bpf-next/arch/sh/include/asm/dwarf.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/dwarf.h`
- Purpose/key symbols: Full SH DWARF unwinder contract when `CONFIG_DWARF_UNWINDER` is enabled. Defines DWARF opcodes/encodings, SH return-address register (`DWARF_ARCH_RA_REG`), unwind data structures (`dwarf_cie`, `dwarf_fde`, `dwarf_frame`, `dwarf_reg`), CFA helpers, module hooks, and assembler CFI macros.
- Dependencies/integration/risks: Depends on compiler, bug, list, module, rb-tree-visible members, and inline register reads for `r14`/`r15`; integrates with module finalization, `.eh_frame` consumers, and assembly via `CFI_*` macros. Major risks are config bifurcation (real unwinder vs comment-macro no-ops), hard `BUG()` on unsupported register reads, and the many binary-format constants that must stay aligned with emitted DWARF/CFI data.
