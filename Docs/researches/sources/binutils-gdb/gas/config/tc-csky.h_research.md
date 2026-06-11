# Research: sources/binutils-gdb/gas/config/tc-csky.h

Source group: `group-000179-f283538819ec`
Grouped report: `Docs/researches/groups/group-000179-f283538819ec_research.md`

## `sources/binutils-gdb/gas/config/tc-csky.h`
Purpose: target registration header for the C-SKY GAS backend. It wires generic assembler hooks and constants to the `tc-csky.c` implementation.

Important symbols/configuration:
- Target identity: `TARGET_ARCH`, `TARGET_FORMAT`, `LISTING_HEADER`, `TARGET_BYTES_BIG_ENDIAN`.
- Hook bindings: `MD_PCREL_FROM_SECTION`, `TC_GENERIC_RELAX_TABLE`, `md_finish`, `md_relax_frag`, `TC_CONS_FIX_NEW`, `TC_FORCE_RELOCATION`, `tc_fix_adjustable`.
- Literal/relax constants shared with emit logic: `PAD_LITERAL_LENGTH`, `PAD_FILL_CONTENT`.
- DWARF configuration: `DWARF2_LINE_MIN_INSN_LENGTH`, `DWARF2_ADDR_SIZE`, `DWARF2_FDE_RELOC_SIZE`, `DWARF2_DEFAULT_RETURN_COLUMN`, `DWARF2_CIE_DATA_ALIGNMENT`, plus CFI/regname hook macros.
- Segment/fix extensions: `map_state`, `csky_segment_info_type`, `struct tls_addend`, `TC_FIX_TYPE`, `TC_INIT_FIX_DATA`.

Dependencies:
- Includes `write.h` for `relax_typeS` and assembler internals.
- Exposes `tc-csky.c` functions as extern hooks.
- `OBJ_ELF` gates the ELF target format function declaration.

Integration role:
- This header is the contract between GAS’s generic machine-dependent framework and the C-SKY backend.
- It enables segment-local mapping-state tracking and extends fixups with TLS literal-origin metadata via `TC_FIX_TYPE`.

Risks:
- Hardcoded DWARF/address sizes assume 32-bit target objects.
- `TARGET_BYTES_BIG_ENDIAN` defaults to 0 while runtime endianness is switched elsewhere, so consumers must respect the dynamic path in `tc-csky.c`.
- Padding constants must remain synchronized with the literal/relax emission logic in `md_convert_frag`.

Study notes:
- Read this file first to understand which generic GAS extension points the backend actually implements.
- `TC_SEGMENT_INFO_TYPE` and `TC_FIX_TYPE` are the two most important structure customizations; they explain later mapping-symbol and TLS-addend behavior in `tc-csky.c`.
