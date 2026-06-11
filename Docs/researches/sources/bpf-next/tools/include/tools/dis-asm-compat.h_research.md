# Research: sources/bpf-next/tools/include/tools/dis-asm-compat.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/tools/dis-asm-compat.h`
- Purpose: compatibility wrapper around binutils disassembler API differences.
- Important symbols: fallback `enum disassembler_style`, `fprintf_styled_ftype`, `fprintf_styled`, `init_disassemble_info_compat`.
- Dependencies: `<stdio.h>`, `<dis-asm.h>`.
- Integration role: isolates binutils-version conditionals so callers can initialize `disassemble_info` uniformly.
- Risks/study notes: on older binutils, `styled_func` is ignored entirely. This header is ABI-bridge code between tool sources and external binutils APIs.
