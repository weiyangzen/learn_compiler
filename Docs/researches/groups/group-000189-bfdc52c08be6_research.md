## `sources/binutils-gdb/gas/config/tc-microblaze.c`

Purpose: GNU `gas` target backend for Xilinx MicroBlaze. It parses MicroBlaze assembly, expands pseudo-instructions, selects section behavior for target-specific directives, builds relaxable fragments, and maps symbolic/immediate operands into BFD relocations and final instruction bytes.

Important symbols/configuration:
- `md_relax_table`: defines relax growth rules for PC-relative, GOT/PLT/TLS, text-rel, and small-data cases; many symbolic immediates can expand from 1 word to 2 words.
- `md_pseudo_table`: adds MicroBlaze directives like `.lcomm`, `.sdata`, `.sdata2`, `.sbss`, `.rodata`, `.weakext`, and aliases like `.data8/.data16/.data32`.
- `opcode_hash_control` and `md_begin()`: load opcode metadata from `microblaze_opcodes` into a hash for fast mnemonic lookup.
- `parse_reg()`: recognizes general registers, special registers (`rpc`, `rmsr`, MMU regs, `rpvrN`, `rfslN`, stack protection regs), with backend-specific validation.
- `parse_imm()`, `match_imm()`, `get_imm_otype()`, `check_got()`: parse symbolic immediates and suffixes like `@GOT`, `@PLT`, `@GOTOFF`, TLS forms, and text-relative forms; populate `expressionS.X_md`.
- `md_assemble()`: main encoder. It switches on `opcode->inst_type`, validates special-register usage, emits raw instruction bytes, and inserts synthesized `imm` instructions when 16-bit immediates overflow.
- `md_convert_frag()`, `md_estimate_size_before_relax()`, `md_apply_fix()`, `tc_gen_reloc()`: relaxation/fixup pipeline from unresolved symbolic operands to relocations and final bytes.
- `microblaze_s_lcomm()`: target-specific `.lcomm` implementation with power-of-two alignment enforcement and BSS frag allocation.
- `INST_BYTE0..3`: centralize endian-aware byte emission.

Dependencies:
- GAS core interfaces from `as.h`, `subsegs.h`, frag/fixup/section helpers, expression parser, and pseudo-op handlers.
- BFD relocation/types via `bfd.h` and many `BFD_RELOC_MICROBLAZE_*` codes.
- Opcode tables and encoding constants from `../opcodes/microblaze-opc.h` and `microblaze-opcm.h`.
- ELF section switching via `obj_elf_change_section`, DWARF line emission via `dwarf2_emit_insn`, and stabs helper naming.

Integration role:
- This is the architecture-specific implementation behind generic GAS hooks: `md_begin`, `md_assemble`, `md_apply_fix`, `md_convert_frag`, `md_atof`, `md_parse_option`, `tc_gen_reloc`, and `cons_fix_new_microblaze`.
- It bridges user assembly syntax to MicroBlaze opcode metadata, GAS frag relaxation, and BFD relocation semantics, especially for small-data anchors and GOT/PLT/TLS addressing.
- Endianness is runtime-configurable and affects every emitted instruction and floating-point literal.

Risks:
- `md_assemble()` is very large and repetitive; register/immediate handling is duplicated across many instruction classes, raising maintenance and inconsistency risk.
- Several failures use `as_fatal`, so malformed operands can hard-stop assembly rather than degrade gracefully.
- Symbolic-immediate behavior is subtle: some cases force relaxable frags, some synthesize `imm`, some leave relocation only. Small mistakes here can silently change codegen size or relocation type.
- Special-register legality is enforced ad hoc by instruction class with `check_spl_reg()`, so new instruction forms could easily miss validation.
- Relaxation depends on section identity (`.sdata/.sbss/.sdata2/.sbss2`, code vs non-code) and exact `fr_opcode` anchor markers `"RO"`/`"RW"`; this is fragile and backend-internal.
- `parse_imm()` temporarily overwrites `@` in the input buffer, restores it later, and adjusts pointers manually; this is delicate parsing state.

Study notes:
- Read `md_assemble()` together with opcode metadata definitions to understand which `inst_type` values exist and how field masks like `RD_MASK`, `IMM_MASK`, `IMM5_MASK` are assigned.
- Track the lifecycle of a symbolic immediate: `parse_imm` -> `frag_var` subtype selection -> `md_estimate_size_before_relax` -> `md_convert_frag` -> `md_apply_fix`/`tc_gen_reloc`.
- The backend expands 32-bit immediates by prepending an `imm` instruction; this is a core MicroBlaze encoding rule reused across multiple instruction families.
- Small-data handling is split between section directives and anchor-based relocation selection (`ROSDA`/`RWSDA`), so section placement directly affects relocation form.

## `sources/binutils-gdb/gas/config/tc-microblaze.h`

Purpose: target configuration header wiring MicroBlaze-specific behavior into GAS via preprocessor hooks, relocation policies, ELF section metadata, and backend function declarations.

Important symbols/configuration:
- `TARGET_ARCH bfd_arch_microblaze` and default `TARGET_BYTES_BIG_ENDIAN 1`: declare architecture and default endian initialization.
- `TC_CONS_FIX_NEW` and `TC_PARSE_CONS_EXPRESSION`: route constant-expression parsing and fixup creation through MicroBlaze-specific logic so `symbol op symbol` and `@GOTOFF`-style expressions preserve relocatability.
- `TC_FORCE_RELOCATION_SECTION(FIXP,SEG) 1`: always preserve relocation sections rather than resolving aggressively.
- `TC_FORCE_RELOCATION_LOCAL(FIX)`: forces selected MicroBlaze GOT/PLT/GOTOFF relocations to stay local.
- `TC_VALIDATE_FIX_SUB(FIX, SEG)`: allows/disallows register-section subtraction based on `md_register_arithmetic`.
- `tc_fix_adjustable(X)`: delegates adjustability policy to `tc_microblaze_fix_adjustable`.
- `md_expr_init` / `md_expr_init_rest`: explicitly preserve backend ownership of `expressionS.X_md`.
- `TC_GENERIC_RELAX_TABLE md_relax_table`, `MD_PCREL_FROM_SECTION`, `MD_APPLY_FIX3`, `TC_HANDLES_FX_DONE`: opt into backend-managed relaxation, PC-relative origin calculation, 3-arg fix application, and explicit `fx_done` handling.
- ELF-specific `TARGET_FORMAT`: runtime-selects `elf32-microblaze` vs `elf32-microblazeel`.
- `ELF_TC_SPECIAL_SECTIONS`: declares `.sdata`, `.sbss`, `.sdata2`, `.sbss2` with MicroBlaze-specific ELF section types/flags.

Dependencies:
- GAS target hook system and generic macros expected by assembler core.
- BFD architecture and relocation enums referenced by relocation-forcing macros.
- `cons_fix_new_microblaze`, `parse_cons_expression_microblaze`, `tc_microblaze_fix_adjustable`, and `md_relax_table` implemented in `tc-microblaze.c`.

Integration role:
- This header is the contract layer between generic GAS and the MicroBlaze backend. It determines which backend routines override default assembler behavior and which target policies are active during parsing, relaxation, fixups, and output formatting.
- It also defines user-visible listing identity (`LISTING_HEADER`) and local-label behavior.

Risks:
- Many behaviors are macro-driven, so backend semantics are spread across compile-time definitions rather than a single code path; changes can have non-obvious effects.
- `TC_FORCE_RELOCATION_SECTION(FIXP,SEG) 1` is intentionally conservative and may increase relocation retention/output complexity.
- `ELF_TC_SPECIAL_SECTIONS` encodes ABI-relevant section flags; mistakes here would affect linker/loader treatment, especially for small-data regions.
- Default big-endian initialization means runtime option parsing must stay correct for little-endian targets.

Study notes:
- Use this file as the map of which GAS extension points MicroBlaze overrides before reading the C backend.
- The most consequential hooks are expression parsing/fix creation, relax-table registration, and relocation-adjustability policy; those explain why `tc-microblaze.c` contains so much custom relocation logic.
- The ELF section macro shows the small-data ABI surface that the C file later relies on during anchor-based relaxation and relocation selection.
