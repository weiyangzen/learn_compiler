# Research: sources/bpf-next/arch/parisc/include/asm/special_insns.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/special_insns.h`
Inline wrappers for privileged/special instructions like `lpa`, `prober_user`, `mfctl`, `mtctl`, `mfsp`, and `mtsp`, with embedded exception-table fixups for faultable accesses. It integrates into MM, TLB, and fault-handling paths; the risks are register clobbers, exception-table format dependence, and subtle codegen branches like the constant-zero `mtsp` fast path.
