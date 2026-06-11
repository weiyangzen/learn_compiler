## `sources/binutils-gdb/gas/config/tc-ia64.c` (chunk 2/2)

**Purpose**
This chunk is the back half of the IA-64 GAS target backend. It covers three main areas visible here: dependency-violation tracking during assembly, instruction parsing/emission for one source line, and target-specific fixup/relocation/alignment/object-file hooks.

**Important symbols and configuration**
- `mark_resources`, `update_dependencies`, `check_dv`: maintain IA-64 dependency-violation state. They register resource usage from opcode dependency tables, clear state on serialization/branch boundaries, and suppress some false positives using predicate-path tracking (`qp_implies`, `md.path`, `CURR_SLOT.qp_regno`).
- Tail of dependency checking logic: emits warnings in `md.explicit_mode`, or silently drops conflicting marked resources otherwise. `md.debug_dv` enables verbose stderr tracing.
- `md_assemble`: the main per-instruction frontend. It:
  - resolves pseudo-ops via `md.pseudo_hash`
  - finds/parses an opcode with `ia64_find_opcode` / `parse_operands`
  - rewrites dynamic ops (`add` -> `addl`/`adds`, `mov` -> `mov.i`/`mov.m`) based on operand shape
  - enforces unit/predicate restrictions (`IA64_OPCODE_NO_PRED`, `hint.b` policy in `md.hint_b`)
  - records source/debug/unwind state
  - runs dependency checking if `md.detect_dv`
  - manages bundle/group boundaries with `emit_one_bundle()` and `insn_group_break()`
- `md_operand`: adds IA-64-specific `[reg]` parsing for index operands, requiring a general register.
- Fixup/relocation pipeline:
  - `ia64_fix_adjustable`, `ia64_force_relocation`, `ia64_pcrel_from_section`
  - `ia64_cons_fix_new`: chooses relocation codes by width, endianness, ABI mode, and pseudo-reloc markers
  - `ia64_gen_real_reloc_type`: large mapping table from pseudo relocation functions (`@fptr`, `@gprel`, `@pcrel`, TLS forms, etc.) to concrete BFD IA-64 relocations
  - `ia64_validate_fix`: rejects addends on `@fptr()` relocs
  - `fix_insn`, `md_apply_fix`, `tc_gen_reloc`: patch encoded instruction bundles or emit external relocs
- Data/layout hooks:
  - `md_atof`: IA-64 float constant encoding, including padded `'X'` format
  - `ia64_md_do_align`, `ia64_handle_align`: flush pending instructions and fill code alignment frags with IA-64 NOP bundles, optionally forcing a stop bit
  - `ia64_float_to_chars_bigendian` / `_littleendian`
  - `ia64_elf_section_change_hook`, `ia64_check_label`
- Alias handling:
  - `dot_alias`, `do_alias`, `ia64_adjust_symtab`
  - `do_secalias`, `ia64_frob_file`
  These defer renaming symbols/sections until object-file writeout.
- `TE_VMS` block: VMS-only `.note` / display-name metadata generation via `ia64_vms_note`.

**Dependencies**
- Heavy coupling to GAS/BFD internals: `fixS`, `fragS`, `symbolS`, `arelent`, `bfd_reloc_code_real_type`, section APIs, hash tables, diagnostics.
- Opcode/dependency metadata comes from external IA-64 tables and helpers visible only by interface here: `ia64_find_opcode`, `get_next_opcode`, `elf64_ia64_operands`, `ia64_find_dependency`, `specify_resource`, `mark_resource`, `instruction_serialization`, `data_serialization`.
- Uses global assembler state extensively: `md`, `CURR_SLOT`, `regdeps`, `unwind`, `align_frag`, `target_big_endian`.

**Integration role**
- This is the assembler backend’s central execution path after parsing: it turns mnemonic + operands into IA-64 bundle state, validates architectural hazards, records unwind/debug metadata, chooses relocation semantics, and finally patches or describes object-file relocations in a BFD-compatible form.
- The alias and VMS hooks show this file also participates late in file emission, not just instruction parsing.

**Risks**
- The dependency checker is stateful and path-sensitive; comments already acknowledge restart-heavy logic and intentional heuristics to avoid false warnings. That makes regressions likely around predication and conditional branches.
- `md_assemble` contains opcode rewriting by string comparison and operand inspection; backend correctness depends on name conventions like `"mov.i"` and `".call"`.
- `fix_insn` manually decodes/re-encodes 128-bit bundles using slot arithmetic and bit slicing. Off-by-one or relocation-kind mistakes here would silently corrupt instructions.
- Relocation selection is table-driven but spread across many switch arms; unsupported combinations currently warn in some cases instead of hard-failing.
- Alignment handling notes a known FIXME when adding a stop bit around `.align 16` plus certain instruction layouts.

**Study notes**
- Read this chunk as three pipelines:
  1. `md_assemble` for source-line to bundle-state flow
  2. `check_dv` for hazard bookkeeping
  3. `ia64_cons_fix_new` -> `ia64_gen_real_reloc_type` -> `md_apply_fix`/`tc_gen_reloc` for relocation lowering
- The most ABI-relevant code here is the pseudo-reloc mapping and instruction patching logic.
- The most architecture-specific logic is predicate-aware dependency suppression and bundle/slot encoding.
