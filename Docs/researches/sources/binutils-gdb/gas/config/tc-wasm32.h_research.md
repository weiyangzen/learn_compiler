# Research: sources/binutils-gdb/gas/config/tc-wasm32.h

Source group: `group-000205-9ba9d775ff0c`
Grouped report: `Docs/researches/groups/group-000205-9ba9d775ff0c_research.md`

## `sources/binutils-gdb/gas/config/tc-wasm32.h`

- Purpose: target configuration header for wasm32, defining ABI/format constants and wiring GAS into the wasm32 backend functions.
- Important symbols/config:
  - `TC_WASM32`, `TARGET_FORMAT "elf32-wasm32"`, `TARGET_ARCH bfd_arch_wasm32`, `TARGET_MACH 1`.
  - Little-endian encoding is enforced via `TARGET_BYTES_BIG_ENDIAN 0` and `md_number_to_chars number_to_chars_littleendian`.
  - Relocation policy is aggressive: `EXTERN_FORCE_RELOC 1`, `TC_FORCE_RELOCATION*` variants all route through `wasm32_force_relocation`, and even local/subtraction forms are forced.
  - PC-relative base is fixed to zero with `MD_PCREL_FROM_SECTION(FIX, SEC) 0`, matching relocation-offset-relative semantics noted in the comment.
  - DWARF assumes 32-bit addresses, min insn length `1`, data alignment `-1`, return column `36`, and enabled CFI.
  - WebAssembly block type byte constants are defined here (`BLOCK_TYPE_*`).
- Dependencies/integration role:
  - Pairs with `tc-wasm32.c` by declaring `wasm32_force_relocation` and `wasm32_fix_adjustable`.
  - Establishes ELF/fixup behavior that the GAS core uses before it reaches backend C code.
- Risks:
  - Forcing relocations broadly means more expressions survive to the linker; that is correct for wasm object semantics, but increases dependence on downstream relocation support.
  - `DWARF2_DEFAULT_RETURN_COLUMN 36` is explicitly marked ABI-dependent; mismatch would produce incorrect unwind/debug info.
- Study notes: this header shows wasm32 is treated as a reloc-heavy ELF target with almost no assembler-time relaxation or symbol folding.
