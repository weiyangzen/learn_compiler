# Research: sources/binutils-gdb/gas/config/tc-cris.c

Source group: `group-000178-9e3acfebfd79`
Grouped report: `Docs/researches/groups/group-000178-9e3acfebfd79_research.md`

## `sources/binutils-gdb/gas/config/tc-cris.c`
Purpose: Full CRIS GAS backend covering instruction parsing, CRIS-specific syntax modes, PIC/TLS relocation suffixes, architecture-version gating, branch/prefix relaxation, and object-format differences between ELF and a.out.

Important symbols/configuration:
- Syntax toggles: `demand_register_prefix`, `symbols_have_leading_underscore`, `.syntax` handlers, `REGISTER_PREFIX_CHAR '$'`.
- Arch model: `enum cris_archs`, `cris_arch`, `cris_arch_from_string`, `cris_insn_ver_valid_for_arch`, `.arch`.
- PIC/TLS support: `pic`, `tls`, `cris_get_reloc_suffix`, `cris_get_specified_reloc_size`.
- Relaxation encoding: `STATE_*` constants, `ENCODE_RELAX`, `md_cris_relax_table`, `cris_relax_frag`, `md_estimate_size_before_relax`, `md_convert_frag`.
- Instruction assembly state: `struct cris_prefix`, `struct cris_instruction`, `cris_process_instruction`, `md_assemble`.
- Auxiliary codegen: `gen_bdap`, `gen_cond_branch_32`, `md_create_short_jump`, `md_create_long_jump`, `cris_number_to_imm`.

Dependencies:
- GAS core parsing/fixup/frag machinery.
- CRIS opcode/register metadata from `opcode/cris.h`.
- DWARF helpers for `.file`, `.loc`, and instruction address tagging.
- BFD object flavor and relocation APIs; behavior differs materially between ELF and a.out.

Integration role:
- Implements a more complex backend than CR16/CRX because CRIS syntax includes prefixes (`BDAP`, `BIAP`, `DIP`, `PUSH`), operand side effects, and architecture-specific opcode legality.
- Emits relaxed branch/prefix sequences, including multi-instruction expansions for long conditional branches and `LAPC`.
- Encodes PIC/TLS suffixes directly in assembly syntax (`:GOT`, `:PLT`, `:GD`, `:TPOFF`, etc.).

Risks:
- The parser is highly stateful and table-format driven; correctness depends on exact `cris_opcodes[].args` conventions.
- Relaxation logic is intricate and split between generic GAS and custom `cris_relax_frag`; subtle segment/symbol cases can miscompile.
- Object-format branching is pervasive (`a.out` vs ELF), especially in reloc emission and symbol handling.
- `cris_process_instruction` multiplexes opcode matching, operand parsing, immediate sizing, prefix construction, and relocation assignment in one large function.
- Many invariants are enforced with `BAD_CASE`/`as_fatal`; malformed tables or new reloc types can fail hard.

Study notes:
- Read in layers: target options and architecture gating first, then prefix parsing (`get_autoinc_prefix_or_indir_op`, `get_3op_or_dip_prefix_op`), then relaxation.
- The most ABI-relevant logic is in relocation suffix parsing, `cris_number_to_imm`, and branch/prefix expansion routines.
- The opcode table schema in `opcode/cris.h` is essential to make sense of argument letters in `cris_process_instruction`.
