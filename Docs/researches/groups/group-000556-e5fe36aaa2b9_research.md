## `sources/binutils-gdb/opcodes/loongarch-opc.c`
Purpose: central opcode/pseudo-opcode catalog for LoongArch in GNU opcodes. It defines register naming tables, macro-expansion templates for assembler pseudos, and the `loongarch_ASEs` registry that groups opcode tables by ISA/extension availability.

Important symbols/configuration:
- `LARCH_opts`: global feature/config state; visible defaults are `.relax = 1` and `.thin_add_sub = 0`. Its nested `ase_*` fields are used everywhere as include/exclude gates.
- `loongarch_insn_length()`: hardcodes 4-byte instruction size for all decoded instructions.
- Register-name tables: `loongarch_r_*`, `loongarch_f_*`, `loongarch_v_normal_name`, `loongarch_x_normal_name`, plus CFI-name variants and deprecated aliases. These are ABI-facing disassembly/assembly string maps.
- Large macro string families such as `INSN_LA_ABS*`, `INSN_LA_PCREL*`, `INSN_LA_GOT*`, `INSN_LA_TLS_*`, `INSN_LA_CALL*`, `INSN_LA_TLS_DESC*`: pseudo-instruction expansions tied to relocation syntax and ABI mode.
- Opcode tables:
  - `loongarch_macro_opcodes`: assembler macros/pseudos (`la.*`, TLS helpers, `call`, `tail`, `ud`).
  - `loongarch_alias_opcodes`: disassembly aliases like `move`, `nop`, `ret`, `jr`, `bltz`.
  - `loongarch_fix_opcodes`, `*_float_opcodes`, `*_load_store_opcodes`, `loongarch_jmp_opcodes`, `loongarch_lsx_opcodes`, `loongarch_lasx_opcodes`, `loongarch_lvz_opcodes`, `loongarch_lbt_opcodes`: raw encoding tables for ISA subsets.
- `loongarch_ASEs[]`: top-level registration table pairing an ASE gate with an opcode array.

Dependencies:
- `opcode/loongarch.h` provides `struct loongarch_opcode`, `struct loongarch_ase`, `insn_t`, operand-format conventions, and ASE members inside `LARCH_opts`.
- `libiberty.h` supplies portability helpers/macros such as `ATTRIBUTE_UNUSED`.

Integration role:
- This file is the data backbone for LoongArch assembler/disassembler behavior in binutils/gdb opcodes.
- Macro entries encode ABI and relocation policy directly, so assembler pseudo lowering and disassembler alias selection both depend on table ordering and ASE gating.
- The visible LSX/LASX/LVZ/LBT tables extend the base ISA with vector, virtualization, and binary-translation instructions.

Risks:
- Table order is semantically significant; alias/specific forms must precede more general matches.
- Huge manually maintained literal tables are prone to mask/opcode drift and copy-paste mistakes.
- Include/exclude gates are easy to misconfigure because they are pointers into mutable global option state.
- Pseudo expansions embed relocation spellings in strings; ABI or relocation changes require synchronized updates here and in parsers/reloc handlers.

Study notes:
- Read this as declarative metadata, not algorithmic code.
- Start with `loongarch_macro_opcodes`, `loongarch_alias_opcodes`, and `loongarch_ASEs[]`; those explain how the rest of the tables are surfaced.
- The register-name arrays are the visible ABI naming contract for pretty-printing and parsing.

## `sources/binutils-gdb/opcodes/m10200-dis.c`
Purpose: MN10200 disassembler entrypoint. It determines instruction length from the first opcode byte, reconstructs the instruction word/extension bytes with the target’s mixed-endian layout, then formats operands by consulting shared opcode metadata.

Important symbols/configuration:
- `print_insn_mn10200()`: public disassembler hook used by BFD/objdump/gdb-style callers.
- `disassemble()`: internal formatter that scans `mn10200_opcodes`, checks `(op->mask & insn) == op->opcode`, verifies decoded byte length, and prints operands.
- Format-to-size mapping:
  - `FMT_1` = 1 byte
  - `FMT_2`/`FMT_4` = 2 bytes
  - `FMT_3`/`FMT_5` = 3 bytes
  - `FMT_6` = 4 bytes
  - `FMT_7` = 5 bytes
- Operand handling is flag-driven via `mn10200_operands`: D/A registers, PSW/MDR names, parenthesized addressing, PC-relative addresses, memory addresses, sign extension, and “extended” split immediates.
- `extra_shift` adjusts register-field extraction for formats whose register bits live in higher bytes.

Dependencies:
- `opcode/mn10200.h` supplies `mn10200_opcodes`, `mn10200_operands`, `FMT_*`, and operand flag definitions.
- `disassemble.h` provides the callback-based `disassemble_info` API (`read_memory_func`, `fprintf_func`, `print_address_func`, `memory_error_func`).
- `opintl.h` provides `_()` for translatable fallback strings.

Integration role:
- This is the runtime consumer of the static opcode/operand tables in `m10200-opc.c`.
- It bridges BFD memory access with the mnemonic/operand metadata, so every objdump/gdb disassembly goes through the length classifier here before table lookup.

Risks:
- Length classification is handwritten and separate from the opcode table; mismatches between classifier logic and table formats would silently misdecode.
- Mixed `bfd_getb16`/`bfd_getl16` usage is architecture-specific and easy to get wrong when extending encodings.
- Sign extension uses C shifts on `long`; behavior is conventional but subtle.
- Unknown-instruction fallback prints raw opcode fragments, which is useful but can mask near-miss table issues.

Study notes:
- Understand `print_insn_mn10200()` first; it explains the odd byte assembly rules.
- Then trace one operand path in `disassemble()` to see how format size, `extra_shift`, and operand flags combine.
- Compare with `m10200-opc.c` to see how the disassembler is almost entirely data-driven after length detection.

## `sources/binutils-gdb/opcodes/m10200-opc.c`
Purpose: shared MN10200 opcode/operand metadata for assembly and disassembly. It defines operand field descriptors and the canonical opcode table, including addressing forms, immediate-promotion behavior, and simulator/debugger-only pseudo instructions.

Important symbols/configuration:
- `mn10200_operands[]`: operand schema table. Each entry defines `bits`, `shift`, and flags such as:
  - register classes: `MN10200_OPERAND_DREG`, `MN10200_OPERAND_AREG`
  - addressing/printing: `MN10200_OPERAND_PAREN`, `MN10200_OPERAND_MEMADDR`, `MN10200_OPERAND_PCREL`
  - semantics: `SIGNED`, `PROMOTE`, `EXTENDED`, `RELAX`, `NOCHECK`, `REPEATED`
  - named special registers: `PSW`, `MDR`
- Local macros like `DN0`, `AN1`, `IMM24_PCREL`, `SD8N_PCREL`, `MEM()`, `MEM2()` make the opcode table readable and encode operand-sequence conventions.
- `mn10200_opcodes[]`: instruction catalog with mnemonic, opcode, mask, format (`FMT_1`..`FMT_7`), and operand list.
- `mn10200_num_opcodes`: exported table size.

Dependencies:
- `opcode/mn10200.h` defines operand/opcode structs, flag bits, and format enums.
- The disassembler in `m10200-dis.c` directly consumes this table; the assembler side also depends on the same metadata.

Integration role:
- Acts as the single source of truth for MN10200 encoding layout.
- The comments explicitly note that ordering matters: the disassembler matches the first suitable entry, so the table is intentionally sorted by specificity and major opcode.
- “Extension” opcodes like `syscall` and `break` are visible toolchain/simulator integration hooks, not just ISA entries.

Risks:
- The table contains many same-mnemonic entries distinguished only by format/mask/operand list; ordering errors would change both decoding and assembly selection.
- Operand flags like `PROMOTE` and `RELAX` imply assembler-side behavior that is not enforced here; consumers must interpret them consistently.
- `MEM()`/`MEM2()` macro expansion is convenient but obscures the exact operand stream unless read carefully.
- Special-purpose entries (`syscall`, `break`) are visible toolchain contracts and can affect debugger/simulator behavior if changed.

Study notes:
- Start with `mn10200_operands[]`; the opcode table is much easier once operand IDs are clear.
- The table documents the ISA compactly: format plus operand macros encode most of the instruction grammar.
- This file is the authoritative reference for which immediates are signed, promotable, PC-relative, or split into extension bytes.

## `sources/binutils-gdb/opcodes/m10300-dis.c`
Purpose: MN10300 disassembler with architecture gating for AM30/AM33/AM33_2 and much more complex variable-length encoding handling than MN10200. It classifies length from the lead byte, reconstructs instruction/extension fields for many format families, then prints operands from shared metadata.

Important symbols/configuration:
- Machine macros:
  - `HAVE_AM33_2`, `HAVE_AM33`, `HAVE_AM30` derive from `info->mach`.
- `print_insn_mn10300()`: external entrypoint; classifies 1-7 byte instruction lengths from leading opcode patterns.
- `disassemble()`: table-driven formatter and extension reconstructor.
- Format-size mapping spans many families: `FMT_S0/S1/S2/S4/S6` and `FMT_D0..D10`.
- Match condition includes machine filtering: `op->machine == 0` or compatible with current `info->mach`.
- Operand decoding supports:
  - general/data/address/indexed register classes
  - split immediates across `insn` and `extension`
  - 24-bit operands
  - FP register encodings with custom bit extraction
  - PC-relative/memory addresses
  - autoincrement `+`
  - register-list pretty printing

Dependencies:
- `opcode/mn10300.h` provides opcode/operand tables, flag bits, format enums, and machine constants.
- `disassemble.h` provides callback-based memory/address/print services.
- `opintl.h` supplies translatable fallback text.

Integration role:
- Runtime decoder for all MN10300-family disassembly in GNU opcodes consumers.
- Strongly coupled to the operand metadata in `mn10300_opcodes`/`mn10300_operands`; this file supplies the imperative part missing from the declarative table, especially for split/extended encodings and machine filtering.
- Visible machine checks mean one opcode database can serve multiple ISA revisions.

Risks:
- Instruction reconstruction is intricate and format-specific; many branches splice bytes differently, so regressions are easy when adding formats.
- Length classification is duplicated logic outside the opcode table, as in MN10200 but with far more cases.
- FP register extraction is nontrivial and relies on encoded conventions documented elsewhere; it is a likely maintenance hotspot.
- Unknown-instruction reporting uses the partially reconstructed `insn`, so debugging decode failures may still require raw-byte inspection.

Study notes:
- Read `print_insn_mn10300()` and `disassemble()` together; unlike simpler targets, length detection and operand extraction are deeply intertwined.
- The machine gating is as important as mask/opcode matching.
- The split/24-bit/FP operand branches are the core complexity; most other behavior follows the same callback-driven disassembler pattern as MN10200.
