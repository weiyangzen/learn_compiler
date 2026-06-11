# Research: sources/bpf-next/tools/arch/x86/include/asm/insn.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/insn.h`
- Public instruction-decoder interface and decoded representation. `struct insn` stores prefixes/REX/VEX/opcode/ModRM/SIB/displacement/immediates plus mode/length state; macros decode ModRM/SIB/REX/VEX/XOP fields; exported functions cover staged decode (`insn_get_prefixes()` through `insn_get_length()` and `insn_decode()`).
- Depends on `asm/byteorder.h` and `inat.h`; endianness changes `struct insn_field` behavior so `value` and `bytes[]` stay coherent. Integration role is a shared parse API for x86 tools/library code. Risks: staged decode means many fields are lazy-populated behind `got` flags, prefix storage only keeps four tracked bytes, and unions alias immediates/moffsets, so consumers must respect decode ordering and semantics.
