# Research: sources/binutils-gdb/gas/config/tc-ns32k.c

Source group: `group-000193-564b60ec9b9a`
Grouped report: `Docs/researches/groups/group-000193-564b60ec9b9a_research.md`

## `sources/binutils-gdb/gas/config/tc-ns32k.c`
Purpose: GAS backend for National Semiconductor 32k assembly. It parses ns32k-specific operand syntax, encodes instructions into an internal instruction form (`iif`), converts that into frags/fixups, and handles ns32k-specific relocation, relaxation, displacement coding, and CPU option parsing.

Important symbols/configuration:
- `addr_modeS`, `iif_entryT`, `struct int_ins_form iif`: core intermediate representation for parsed operands and whole instructions.
- `addr_mode`, `get_addr_mode`, `parse`, `encode_operand`, `convert_iif`: main pipeline from text operand to emitted bytes/fixups.
- `md_number_to_disp`: encodes ns32k Huffman-style displacements, distinct from ordinary immediates.
- `fix_new_ns32k[_exp]`, `md_apply_fix`, `md_convert_frag`, `md_estimate_size_before_relax`: target hooks for relocation/fixup/relaxation.
- `cpureg`/`mmureg` tables plus `-m32032` / `-m32532` and `--disp-size-default=<1|2|4>` control architecture register naming and default unresolved displacement size.

Dependencies:
- GAS core APIs from `as.h`: `frag_*`, `fix_new*`, `expression`, symbol/section utilities, diagnostics.
- `opcode/ns32k.h`: opcode table (`ns32k_opcodes`) and operand metadata such as `default_modec`, `default_model`, `opcode_seed`, `im_size`.
- BFD relocation enums for ns32k-specific immediate/displacement relocations.
- `bit_fix.h`-style support via included header path chain; bitfield fixups are used heavily for packed instruction fields.

Integration role:
- `md_begin` builds the opcode hash from `ns32k_opcodes`.
- `md_assemble` resets scratch storage, parses one line, then emits frags/fixups.
- Header-defined extra frag/fix fields let pcrel calculations reference opcode start, which is required because ns32k displacements are relative to instruction start, not operand location.
- `tc_gen_reloc` maps GAS fixups to BFD relocations for final object emission.

Risks:
- Parsing is destructive: functions null-terminate and rewrite operand substrings in-place (`addr_mode`, `parse`), so correctness depends on mutable scratch buffers.
- `PRIVATE_SIZE` is fixed at 256 bytes for temporary operand text; complex/default-expanded operands could stress this.
- Global mutable state (`desc`, `exprP`, `addr_modeP`, `iif`, `freeptr`) makes control flow fragile and non-reentrant.
- Relaxation and pcrel handling are subtle; the custom opcode-frag tracking exists because naive stored offsets become wrong when earlier operands relax.
- Some legacy compatibility paths (`SEQUENT_COMPATABILITY`, `bsr` hack) are specialized and easy to regress.

Study notes:
- The file is best read as a three-stage assembler: text parse -> `iif` assembly -> frag/fix emission.
- The unusual part is ns32k displacement encoding and the split between ordinary immediates, displacements, and bitfield fixups.
- `size == 0` in `iif` means relaxable/unknown displacement size; `size == 42` is a sentinel for pure bitfield patching of existing bytes.
