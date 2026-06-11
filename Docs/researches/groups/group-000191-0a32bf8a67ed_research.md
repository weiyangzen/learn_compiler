## `sources/binutils-gdb/gas/config/tc-moxie.c`
Purpose: GAS backend for Moxie assembly. It tokenizes mnemonics, parses a small set of operand forms, emits instruction words plus fixups, handles endianness options, floating literals, relocation application, and relocation object generation.

Important symbols/configuration:
- `opcode_hash_control`: opcode lookup table built in `md_begin()` from `moxie_form{1,2,3}_opc_info`.
- `target_big_endian`: global runtime switch used by parsing, encoding, and fixup writeback.
- `md_assemble()`: core instruction encoder; dispatches on `opcode->itype` such as `MOXIE_F1_AB`, `MOXIE_F1_A4`, `MOXIE_F3_PCREL`.
- `parse_register_operand()`: accepts `$fp`, `$sp`, `$r0`..`$r13`; returns architectural register index offset by `+2`, so encoding depends on Moxie-specific register numbering.
- `md_apply_fix()`: resolves `BFD_RELOC_{8,16,32}` and `BFD_RELOC_MOXIE_10_PCREL`.
- `tc_gen_reloc()` and `md_pcrel_from()`: backend relocation semantics for linker-visible fixups.

Dependencies:
- GAS core APIs: `expression`, `frag_more`, `fix_new_exp`, `dwarf2_emit_insn`, `as_bad/as_warn`.
- Moxie opcode/ELF definitions from `opcode/moxie.h` and `elf/moxie.h`.
- BFD arch/reloc helpers such as `bfd_set_arch_mach`, `bfd_reloc_type_lookup`.

Integration role:
- This is the target-specific assembler implementation behind `tc-moxie.h` macros.
- Produces ELF32 big/little Moxie objects and emits relocations the linker must understand, especially 10-bit PC-relative branches.

Risks:
- `pending_reloc` is only checked for cleanup; visible code never sets or clears it, so its real lifecycle must be elsewhere or dead.
- Register parsing is strict and somewhat ad hoc; malformed names trigger `ignore_rest_of_line()`, which can mask later diagnostics.
- PC-relative branch range is hard-coded to `[-1024, 1022]` bytes with bit 0 discarded; off-by-one misunderstandings are easy.
- Only `BFD_RELOC_32` and `BFD_RELOC_MOXIE_10_PCREL` are linker-relocatable in `tc_gen_reloc()`; 8/16-bit symbolic operands must be assembly-time constants.

Study notes:
- Operand-class switch in `md_assemble()` is the fastest way to map Moxie syntax to emitted word layout.
- Endianness affects both instruction/fixup placement and byte extraction via `md_number_to_chars()` / `md_chars_to_number()`.
- `md_atof()` emits IEEE words in target order, but only supports `f` and `d`.

## `sources/binutils-gdb/gas/config/tc-moxie.h`
Purpose: compile-time GAS target glue for the Moxie backend.

Important symbols/configuration:
- `TC_MOXIE`, `TARGET_ARCH bfd_arch_moxie`.
- `TARGET_FORMAT`: runtime-selected between `"elf32-bigmoxie"` and `"elf32-littlemoxie"` via `target_big_endian`.
- `TARGET_BYTES_BIG_ENDIAN 1`: default target byte order unless overridden by `-EL`.
- `WORKING_DOT_WORD`: standard `.word` handling.
- `md_estimate_size_before_relax` / `md_convert_frag`: deliberately fatal, meaning this backend does not implement instruction relaxation.
- `md_section_align(SEGMENT, SIZE) (SIZE)`: no backend-specific section alignment changes.

Dependencies:
- Consumed by generic GAS code and paired with implementations in `tc-moxie.c`.

Integration role:
- Declares backend capabilities and hooks so GAS routes assembly, format selection, and section handling through the Moxie implementation.

Risks:
- No relax support; any future variable-length branch optimization would require new hooks rather than incremental changes.
- `TARGET_FORMAT` depends on runtime global state, so option parsing order matters.

Study notes:
- This header is intentionally thin; most target behavior is runtime in `tc-moxie.c`.

## `sources/binutils-gdb/gas/config/tc-msp430.c`
Purpose: full MSP430/MSP430X/MSP430Xv2 GAS backend. It handles option parsing, ISA/microcontroller selection, operand parsing, instruction encoding, polymorphic branch expansion, relaxation, fixup/reloc generation, ABI attribute validation/emission, profiler pseudo-op support, and target-specific hazards/errata handling.

Important symbols/configuration:
- ISA selection: `selected_isa`, `target_is_430x()`, `target_is_430xv2()`.
- Global mode flags: `msp430_enable_relax`, `msp430_enable_polys`, `large_model`, interrupt-NOP controls, data-region controls, silicon errata bitfields.
- Opcode lookup: `msp430_hash` populated from `msp430_opcodes` in `md_begin()`.
- Operand parsers: `msp430_srcoperand()` and `msp430_dstoperand()` implement MSP430 addressing modes, immediate-part extractors (`#lo/#hi/#llo/#lhi/#hlo/#hhi`), constant-generator folding, 20-bit checks, and symbolic/PC-relative handling.
- Core encoder: `msp430_operands()` handles all instruction formats, extended instructions, synthetic instructions like `BRA`/`MOVA`/`RETA`, repeat instructions, branch relaxable forms, and emits `fix_new_exp()` relocations.
- Relaxation machinery: `md_relax_table`, `md_estimate_size_before_relax()`, `md_convert_frag()`, `msp430_relax_frag()`.
- ABI/object attributes: `msp430_object_attribute()` validates `.mspabi_attribute` and `.gnu_attribute`; `msp430_md_finish()` emits final ELF attributes.
- Section/runtime hooks: `msp430_make_init_symbols()`, `msp430_section()`, `msp430_frob_section()`, `.comm/.lcomm` wrappers force crt0 helper symbol references.
- Profiling support: `.profiler` pseudo-op writes structured records into `.profiler`.
- Fixups/relocs: `md_apply_fix()`, `tc_gen_reloc()`, `msp430_force_relocation_local()`, `msp430_fix_adjustable()`, `msp430_allow_local_subtract()`, `msp430_insert_uleb128_fixes()`.

Dependencies:
- GAS core: frags, fixups, pseudo-op parsing, symbol/section APIs, DWARF hooks.
- MSP430 opcode and ELF attribute/reloc definitions from `opcode/msp430.h` and `elf/msp430.h`.
- BFD ELF attribute APIs such as `bfd_elf_add_proc_attr_int` / `bfd_elf_add_obj_attr_int`.
- `libiberty` helpers like `startswith`, `ARRAY_SIZE`, `xmemdup`.

Integration role:
- This is the authoritative assembler implementation for MSP430-family ELF output.
- It sits at the boundary between front-end assembly syntax and linker-visible relocation/relaxation semantics.
- It also coordinates with MSP430 runtime/linker conventions by synthesizing references like `__crt0_init_bss`, `__crt0_movedata`, and array-runner symbols.

Risks:
- Statefulness is high: interrupt hazard tracking, repeat counts, relaxation state, and errata logic all rely on static mutable state inside `msp430_operands()`.
- Relaxation intentionally changes branch sizes and blocks some symbol-difference folding; subtle linker/assembler interactions are central here.
- Interrupt NOP insertion/warnings are architecture- and option-sensitive; wrong defaults or future opcode additions can create silent hazard gaps.
- Operand parsing mutates strings in place (`*h = 0` for indexed mode), so callers must supply writable buffers.
- Huge MCU table drives `-mmcu`; maintenance must stay in sync with GCC per the file comment.
- Many relocation cases are MSP430X-specific and encode upper 4 bits into extension words; easy place for regressions.

Study notes:
- Read `msp430_srcoperand()` first; most later encoding logic assumes its `reg/am/ol/mode/vshift/expp` contract.
- `try_encode_mova()` is a focused sub-encoder for 20-bit address move aliases and a good entry point for MSP430X-specific syntax.
- The relaxation pipeline for polymorphic branches is split across opcode tables (`msp430_rcodes`/`hcodes`), `frag_variant`, `md_estimate_size_before_relax()`, and `md_convert_frag()`.
- `msp430_md_finish()` is important: backend work continues after parsing ends, especially uleb128 relocs and attribute emission.

## `sources/binutils-gdb/gas/config/tc-msp430.h`
Purpose: compile-time target contract for the MSP430 backend.

Important symbols/configuration:
- ELF target basics: `TARGET_FORMAT "elf32-msp430"`, `TARGET_ARCH bfd_arch_msp430`, little-endian `TARGET_BYTES_BIG_ENDIAN 0`.
- `MD_APPLY_FIX3`, `MD_APPLY_SYM_VALUE(FIX) 0`, `TC_HANDLES_FX_DONE`: fixup semantics expected by GAS.
- `MD_PCREL_FROM_SECTION`, `md_relax_frag`, `TC_FORCE_RELOCATION_LOCAL`, `tc_frob_section`, `tc_fix_adjustable`, `md_finish`, `md_allow_local_subtract`: wire generic GAS calls into MSP430-specific implementations.
- `NUMBERS_WITH_SUFFIX 1`: enables hex constants with `h` suffix.
- `RELOC_EXPANSION_POSSIBLE`, `MAX_RELOC_EXPANSION 2`: `tc_gen_reloc()` may emit relocation pairs.
- `TC_FORCE_RELOCATION_SUB_SAME(...)`: keeps relocations for code/debugging symbol differences to preserve linker relaxation correctness.
- `md_allow_eh_opt 0`: disables DWARF CFI optimization due to relocation needs.
- `TC_OBJ_ATTR_v1 1`: advertises object attribute support.

Dependencies:
- Consumed by generic GAS; implemented mostly in `tc-msp430.c`.

Integration role:
- Encodes the policy that MSP430 linker relaxation is more important than aggressive assembler-time constant folding.
- Exposes backend-specific behavior for relocations, symbol subtraction, section frobbing, and finalization.

Risks:
- Several macros intentionally force relocations to remain; changing them can silently break linker relaxation or debug frame correctness.
- Header comments explain semantic constraints that are easy to overlook when modifying fixup behavior.

Study notes:
- This header is dense with policy knobs; it is the quickest summary of why MSP430 behaves differently from simpler GAS ports.

## `sources/binutils-gdb/gas/config/tc-mt.c`
Purpose: GAS backend for Morpho Technologies MT architectures, implemented on top of CGEN-generated instruction descriptions. It mainly selects architecture variants, delegates encoding to CGEN, enforces pipeline/scheduling hazard warnings, and maps operand types to relocations.

Important symbols/configuration:
- Architecture selection: `mt_mach`, `mt_mach_bitmask`, `mt_flags`, `mt_arch`, driven by `-march=...`.
- `no_scheduling_restrictions`: disables hazard diagnostics with `-nosched`.
- `md_begin()`: opens CGEN CPU descriptor with big-endian mode, initializes assembler tables, sets ELF flags and BFD machine, enables `$`-hex literals.
- `md_assemble()`: uses `mt_cgen_assemble_insn()` plus `gas_cgen_finish_insn()`, then applies backend hazard heuristics based on instruction attributes.
- Hazard tracking state: delayed-load register tracking, previous branch/memory/IO/arithmetic flags, conditional-branch checks.
- `md_cgen_lookup_reloc()`: operand-type to reloc mapping for `IMM16O`, `IMM16`, `IMM16Z`, `LOOPSIZE`.
- `mt_apply_fix()` and `mt_fix_adjustable()`: mostly delegate to CGEN/GAS while adjusting PC-relative 32-bit relocations and suppressing adjustment of external/weak symbols.

Dependencies:
- GAS + CGEN stack: `cgen.h`, `mt-desc.h`, `mt-opc.h`, `gas_cgen_*` helpers.
- ELF MT definitions from `elf/mt.h`.
- DWARF line info via `dwarf2_emit_insn`.

Integration role:
- Thin target backend around CGEN-generated instruction semantics.
- Adds architecture flagging and user-facing warnings for pipeline scheduling hazards that CGEN encoding alone would not catch.

Risks:
- Scheduling checks are warning-only and stateful; they do not prevent emission of hazardous instruction streams.
- Hazard logic is architecture-conditional and partially tied to specific operand fields like `f_sr1`, `f_sr2`, `f_dr`, `f_drrr`; new CGEN descriptions must preserve these assumptions.
- `md_estimate_size_before_relax()` is fatal and `md_convert_frag()` empty, so no relaxation path exists.
- `md_assemble()` hardcodes `dwarf2_emit_insn(4)`, consistent with 32-bit fixed-width instructions, so any future variable-length ISA extension would need structural changes.

Study notes:
- This backend is best understood as “CGEN encoding + manual hazard checker”.
- `md_cgen_lookup_reloc()` is the key place where CGEN operand numbering becomes BFD relocation semantics.

## `sources/binutils-gdb/gas/config/tc-mt.h`
Purpose: target header wiring GAS generic machinery to the MT CGEN-based backend.

Important symbols/configuration:
- `TARGET_ARCH bfd_arch_mt`, `TARGET_FORMAT "elf32-mt"`, `TARGET_BYTES_BIG_ENDIAN 1`.
- `DWARF2_LINE_MIN_INSN_LENGTH 4`: all MT instructions are 32-bit aligned/fixed-width for line mapping.
- `LOCAL_LABELS_FB 1`, `DIFF_EXPR_OK`, `WORKING_DOT_WORD`.
- `LITERAL_PREFIXPERCENT_BIN`: target-specific numeric literal syntax knob.
- Hooks/delegation: `md_apply_fix mt_apply_fix`, `MD_PCREL_FROM_SECTION`, `tc_gen_reloc gas_cgen_tc_gen_reloc`, `md_operand gas_cgen_md_operand`, `TC_FORCE_RELOCATION`, `tc_fix_adjustable`.

Dependencies:
- Pairs with `tc-mt.c` and CGEN support code.

Integration role:
- Declares MT as a CGEN-managed ELF backend with big-endian output and fixed 4-byte instruction granularity.

Risks:
- Because relocation generation is delegated to `gas_cgen_tc_gen_reloc`, backend-specific relocation correctness depends on the operand typing and `md_cgen_lookup_reloc()` behavior in `tc-mt.c`.
- Fixed 4-byte instruction assumptions are embedded at the header level.

Study notes:
- Compared with MSP430/Moxie, this header is minimal because most heavy lifting is pushed into CGEN and generic GAS hooks.
