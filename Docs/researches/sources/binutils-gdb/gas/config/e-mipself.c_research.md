# Research: sources/binutils-gdb/gas/config/e-mipself.c

Source group: `group-000172-95d15f8bb667`
Grouped report: `Docs/researches/groups/group-000172-95d15f8bb667_research.md`

## `sources/binutils-gdb/gas/config/e-mipself.c`
Purpose: macro-instantiated MIPS ELF emulation definitions for big-endian, little-endian, and default-endian modes in one translation unit.

Important symbols/configuration:
- Reuses `emul-target.h` three times with different macro sets:
  - `"mipsbelf"` / `mipsbelf` / `emul_default_endian 1`
  - `"mipslelf"` / `mipslelf` / `emul_default_endian 0`
  - `"mipself"` / `mipself` / `emul_default_endian 2`
- Uses `&elf_format_ops` throughout.

Dependencies:
- `as.h`, `emul.h`, `emul-target.h`.

Integration role:
- Generates multiple MIPS ELF emulation descriptors without duplicating template code, likely enabling assembler selection by configured emulation name.

Risks:
- Multiple include-pass macro generation is concise but brittle; incorrect `#undef` hygiene would silently cross-contaminate definitions.
- Endian mode values are magic constants here and require template/shared-code context to interpret.

Study notes:
- This is a good example of GNU binutils’ macro-template style for target matrix expansion.
