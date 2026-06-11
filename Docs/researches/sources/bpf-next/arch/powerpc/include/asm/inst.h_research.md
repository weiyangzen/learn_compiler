# Research: sources/bpf-next/arch/powerpc/include/asm/inst.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/inst.h`
- Purpose: PowerPC instruction value abstraction, including prefixed-instruction handling and safe fetch/copy helpers.
- Important symbols: `get_user_instr()` / `__get_user_instr()`, `ppc_inst_t` helpers `ppc_inst_val()`, `ppc_inst()`, `ppc_inst_prefix()`, `ppc_inst_prefixed()`, `ppc_inst_len()`, `ppc_inst_next()`, `ppc_inst_as_ulong()`, `ppc_inst_write()`, `copy_inst_from_kernel_nofault()`.
- Dependencies/integration: depends on opcode definitions, disassembly helpers, user-access macros, endian/layout differences between PPC32 and PPC64, and prefixed opcode `OP_PREFIX`.
- Risks/study notes: prefixed instructions are 8 bytes only on PPC64. `ppc_inst_as_ulong()` encodes endianness-sensitive packing, which matters for raw writes.
