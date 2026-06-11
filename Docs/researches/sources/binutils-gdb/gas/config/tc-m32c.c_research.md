# Research: sources/binutils-gdb/gas/config/tc-m32c.c

Source group: `group-000186-9f7ff4a9cef5`
Grouped report: `Docs/researches/groups/group-000186-9f7ff4a9cef5_research.md`

## `sources/binutils-gdb/gas/config/tc-m32c.c`
- GAS backend for Renesas M16C/M32C. It selects CPU/ISA, initializes the CGEN assembler description, parses instructions, drives relaxation, and emits ELF/BFD relocations/fixups.
- Important configuration/state: `m32c_mach`, `cpu_mach`, `m32c_relax`, `m32c_flags`, and `m32c_isa`. `md_parse_option` supports `--m16c`, `--m32c`, `--relax`, and `--h-tick-hex`, updating ELF CPU flags and selected ISA.
- Instruction assembly is CGEN-based in `md_begin`/`md_assemble`, but there is target-local preprocessing for M32C-only indirect operand syntax via `m32c_indirect_operand`. That function rewrites `[[...]]` / `[abs]`, emits synthetic marker instructions like `src-indirect`, then re-enters `md_assemble`.
- Relaxation is table-driven but highly target-specific. `md_relax_table`, `subtype_mappings`, `insn_to_subtype`, `md_estimate_size_before_relax`, and `md_convert_frag` cooperatively widen branches/jumps/calls and patch opcode bytes manually. Linker-relax support uses custom relocs such as `BFD_RELOC_M32C_RL_JUMP`.
- Relocation integration is split across `md_cgen_lookup_reloc`, `m32c_cons_fix_new`, `m32c_apply_fix`, `tc_gen_reloc`, `m32c_force_relocation`, and `m32c_fix_adjustable`. The operand-to-reloc table is large and explicit, covering PC-relative and absolute 8/16/24/32-bit operand forms.
- Dependencies are the GAS core, BFD/ELF M32C definitions, and CGEN-generated opcode/operand metadata from `m32c-desc.h` and `m32c-opc.h`.
- Risks: many hard-coded opcode rewrites/addends in `md_convert_frag`; `abort()` on unmapped relax states; subtle recursion through `m32c_indirect_operand`; and mixed endian assumptions are easy to misread because CGEN is opened with `CGEN_ENDIAN_BIG` while data emission uses `number_to_chars_littleendian`.
- Study notes: trace `rl_for`/`relaxable` attributes from CGEN into `md_assemble`, then follow a relaxable branch through `frag` subtype selection into `md_convert_frag`.
