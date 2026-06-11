# Research: sources/bpftool/include/uapi/linux/const.h

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/include/uapi/linux/const.h`
- Purpose: shared constant/bit/align macros usable from both C and assembler.
- Important symbols: `_AC`, `_AT`, `_UL`, `_ULL`, `_BITUL`, `_BITULL`, `_BIT128`, `__ALIGN_KERNEL`, `__ALIGN_KERNEL_MASK`, `__KERNEL_DIV_ROUND_UP`.
- Dependencies: none beyond preprocessor environment and C type system.
- Integration role: indirectly supports other UAPI headers, especially alignment helpers used in netlink mmap macros.
- Risks: dual C/asm behavior means subtle type differences are intentional; misuse can cause truncation or sign issues. `_BIT128` is explicitly unavailable for asm.
- Study notes: this header is infrastructure, not bpftool-specific logic; relevant mainly because other UAPI headers depend on its alignment conventions.
