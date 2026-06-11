# Research: sources/binutils-gdb/gas/config/tc-microblaze.h

Source group: `group-000189-bfdc52c08be6`
Grouped report: `Docs/researches/groups/group-000189-bfdc52c08be6_research.md`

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
