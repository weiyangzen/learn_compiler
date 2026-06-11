# Research: sources/binutils-gdb/gas/config/tc-hppa.c

Source group: `group-000182-f920a65f873f`
Grouped report: `Docs/researches/groups/group-000182-f920a65f873f_research.md`

## `sources/binutils-gdb/gas/config/tc-hppa.c`

PA-RISC backend implementation for GAS. It owns instruction parsing/encoding, HPPA-specific reloc/fixup handling, pseudo-op behavior, unwind metadata generation, object-format branching for ELF vs SOM, and assembler startup/finalization for this target.

Important symbols and configuration:
- `OBJ_ELF` vs `OBJ_SOM` gates large parts of behavior: relocation enums/types, symbol payload types, unwind section naming, pseudo-op semantics, debug/unwind handling, default spaces/subspaces, and linker-facing conventions.
- `struct pa_it the_insn` is the per-instruction assembly result: encoded opcode, parsed expression, relocation kind, field selector, operand format, PC-relative flag, and arg relocation bits.
- `struct hppa_fix_struct` extends GAS `fixS` with HPPA-specific relocation metadata: selector (`fx_r_field`), format, arg relocation bits, and original segment.
- `struct call_info` / `struct unwind_table` / `struct unwind_desc` track procedure-level metadata from `.proc/.callinfo/.entry/.exit`; ELF materializes `.PARISC.unwind` entries, SOM emits marker relocations (`R_HPPA_ENTRY`, `R_HPPA_EXIT`).
- `pre_defined_registers`, `fp_cond_map`, and `selector_table` are key parse tables for register names, FP compare conditions, and field selectors (`L%`, `R%`, etc.).
- `md_pseudo_table[]` registers HPPA directives such as `.proc`, `.callinfo`, `.entry`, `.exit`, `.export`, `.import`, `.space`, `.subspace`, and special string/block directives.

Dependencies and integration:
- Depends heavily on generic GAS state/functions from `as.h` and friends: `expression`, `fix_new[_exp]`, `frag_more`, `subseg_set`, symbol-table helpers, `cons`, `stringer`, `s_*` pseudo-op helpers.
- Depends on HPPA opcode/relocation support from `opcode/hppa.h` and `bfd/libhppa.h`: opcode table `pa_opcodes`, encoding helpers like `re_assemble_*`, format detection, relocation-type expansion, field adjustment.
- ELF path integrates with DWARF/CFI via `dwarf2dbg.h`, `dwarf2_emit_label`, `dwarf2_emit_insn`, `hppa_cfi_frame_initial_instructions`, and final function-size fixups in `elf_hppa_final_processing`.
- SOM path adds its own section/space model via dictionary chains and custom section/subsection attribute propagation to BFD backends.

Core flow:
- `md_begin` sets default architecture level, builds opcode hash, initializes SOM spaces, and prepares dummy symbols.
- `md_assemble` ensures procedure-label association, calls `pa_ip` to parse/encode one instruction, emits 4 bytes, then attaches a relocation via `fix_new_hppa` if needed.
- `pa_ip` is the main parser: it matches an opcode form from `pa_opcodes`, consumes operand mini-language characters, validates ranges/alignment, selects relocations for symbolic expressions, and promotes architecture level when required.
- `md_apply_fix`, `tc_gen_reloc`, `hppa_fix_adjustable`, and `hppa_force_relocation` together decide whether a value can be resolved locally, how it is inserted into instruction bitfields, and what relocation records are emitted for linker participation.

Risks and sharp edges:
- Extremely stateful: globals like `within_procedure`, `within_entry_exit`, `callinfo_found`, `last_call_desc`, `last_call_info`, `strict`, `expr_parse_end`, and `current_space/current_subspace` mean parse correctness depends on directive ordering.
- `pa_ip` is large and brittle; operand parsing is encoded as a custom character DSL from opcode table entries, so small changes can silently affect many mnemonics.
- Several behaviors rely on hidden marker symbols such as `"$global$"`, `"$segrel$"`, `"$PIC_pcrel$0"`, and TLS markers; `fix_new_hppa` strips these after classification, so relocation meaning is inferred from transient expression shape.
- Range/alignment rules for branches and selectors are subtle, especially with LR/RR-style selectors and PC-relative “-8” adjustments; `hppa_fix_adjustable` explicitly blocks symbol reduction in cases that would break rounding semantics.
- SOM/ELF divergence is deep, not cosmetic. Unwind generation, section modeling, symbol typing, and relocation emission differ materially, so changes must be audited on both paths.
- There are a few admitted rough spots in comments: global `expr_parse_end`, unsupported `.enter/.leave`, duplicate label/proc handling, and compatibility hacks for HP assemblers.

Study notes:
- Start with `md_begin`, `md_assemble`, `pa_ip`, `fix_new_hppa`, `md_apply_fix`, and `tc_gen_reloc`; that gives the full instruction-to-object pipeline.
- Then trace procedure metadata through `.proc` → `.callinfo` → `.entry/.exit/.procend` and compare ELF vs SOM unwind output.
- For relocation semantics, study the `is_*_relative` macros plus `cons_fix_new_hppa`, `hppa_fix_adjustable`, and `hppa_force_relocation`.
- For syntax coverage, `md_pseudo_table[]` is the best directory of target directives.
