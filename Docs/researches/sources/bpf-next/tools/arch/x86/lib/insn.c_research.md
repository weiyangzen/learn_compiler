# Research: sources/bpf-next/tools/arch/x86/lib/insn.c

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/lib/insn.c`
- Core x86 instruction decoder implementation. It incrementally decodes prefixes, emulate prefixes, REX/REX2, VEX/EVEX/XOP, opcode bytes, ModRM, SIB, displacement, immediates/moffsets, length, and RIP-relative mode into `struct insn`.
- Depends on `inat.h`, `insn.h`, `linux/unaligned.h`, `linux/errno.h`, `linux/kconfig.h`, and `emulate_prefix.h`. Integration role is shared low-level decode infrastructure for x86 tools that need instruction-length or operand inspection without executing code.
- Risks/study notes: truncated buffers return `-ENODATA`, structurally invalid encodings return `-EINVAL`, decode is capped at `MAX_INSN_SIZE`, and several ambiguities are resolved with architecture-specific heuristics (legacy-prefix deduplication, VEX-vs-LES/LDS/BOUND, XOP-vs-`Grp1A`). Study in decode order; each stage mutates `next_byte`, operand/address sizes, and sometimes `attr`.
