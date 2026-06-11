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

## `sources/binutils-gdb/gas/config/tc-hppa.h`

Target integration header for the HPPA GAS backend. It exposes only the backend hooks/macros that generic GAS expects, while selecting object format, relocation policies, label handling, DWARF behavior, and a few PA-specific parser rules.

Important symbols and configuration:
- Declares the target as big-endian HPPA: `TARGET_BYTES_BIG_ENDIAN`, `TARGET_ARCH bfd_arch_hppa`, `WORKING_DOT_WORD`.
- Chooses BFD target format based on `OBJ_ELF`/`OBJ_SOM`, `TARGET_ARCH_SIZE`, and OS flavor (`TE_LINUX`, `TE_NetBSD`).
- Exposes core backend hooks from `tc-hppa.c`: `pa_define_label`, `parse_cons_expression_hppa`, `cons_fix_new_hppa`, `hppa_force_relocation`, `pa_check_eof`, `hppa_force_reg_syms_absolute`, plus ELF-only final-processing/CFI helpers.
- Wires HPPA behavior into GAS through macros:
  - `tc_frob_file -> pa_check_eof`
  - `tc_frob_label(sym) -> pa_define_label(sym)`
  - `TC_PARSE_CONS_EXPRESSION`, `TC_CONS_FIX_NEW`
  - `tc_fix_adjustable`, `TC_FORCE_RELOCATION`
  - `TC_VALIDATE_FIX_SUB` to allow PA PIC/register arithmetic cases
  - `md_optimize_expr -> hppa_force_reg_syms_absolute`
- `TC_EOL_IN_INSN` is notable: `!` is end-of-line except when used after a comma inside an instruction.

Dependencies and integration role:
- Pulls in BFD HPPA headers (`elf32-hppa.h`, `elf64-hppa.h`, or `som.h`) to align assembler-side relocation/symbol logic with object format backends.
- Defines symbol-pruning behavior via `tc_frob_symbol`: ELF path suppresses unused undefined/default-visibility and synthetic marker symbols; SOM path suppresses unused imports and local absolutes.
- Enables difference expressions (`DIFF_EXPR_OK`) for SOM and ELF with caveats captured in backend code.
- ELF-only block configures DWARF/CFI integration, including register mapping, default return column, FDE relocation sizes, and HP-UX-specific `.eh_frame` mutability.

Risks and sharp edges:
- The header contains substantial object-format policy, despite comments warning against it; behavior is split between this file and `tc-hppa.c`, so semantic changes often require touching both.
- Several macros encode non-obvious backend contracts, especially `tc_frob_symbol`, `TC_FORCE_RELOCATION`, `TC_VALIDATE_FIX_SUB`, and ELF `md_elf_symbol_type[_change]`; these can affect linker-visible output without any local call sites.
- ELF and SOM differ in what symbols are pruned and what difference expressions are legal, so build-mode changes can alter emitted objects in surprising ways.

Study notes:
- Read this header as the interface layer between generic GAS and `tc-hppa.c`.
- For behavior questions, map each macro here to its implementation in `tc-hppa.c`; this file tells you which backend entry points matter most.
- Pay special attention to the ELF-only DWARF and symbol-type macros if investigating debug info or `millicode` symbol semantics.
