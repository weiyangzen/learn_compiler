# Research: sources/binutils-gdb/bfd/coff-mips.c

Source group: `group-000089-65b269c14d32`
Grouped report: `Docs/researches/groups/group-000089-65b269c14d32_research.md`

## `sources/binutils-gdb/bfd/coff-mips.c`
- Purpose: MIPS ECOFF backend, combining generic COFF section machinery with ECOFF-specific symbol/debug/relocation formats and MIPS relocation semantics.
- Important symbols/configuration: `mips_howto_table[]` defines MIPS ECOFF relocations (`REFHALF`, `REFWORD`, `JMPADDR`, `REFHI`, `REFLO`, `GPREL`, `LITERAL`, `PCREL16`); `mips_ecoff_backend_data` is the central backend descriptor; `mips_relocate_section()` is the ECOFF final/relocatable link relocation engine.
- Dependencies: depends on both COFF and ECOFF stacks: `coff/internal.h`, `coff/ecoff.h`, `libcoff.h`, `libecoff.h`, plus swapped-structure headers from `coffswap.h` and `ecoffswap.h`.
- Integration role: this backend does not use `coffcode.h`; instead it builds an `ecoff_backend_data` structure and three `bfd_target`s (`ecoff-littlemips`, `ecoff-bigmips`, `ecoff-biglittlemips`) around ECOFF-specific swap/relocation hooks.
- Relocation details: `mips_generic_reloc()` short-circuits many relocatable-output cases; `mips_refhi_reloc()` and `mips_reflo_reloc()` cooperate through a saved HI-reloc list to handle carry from LO to HI; `mips_gprel_reloc()` uses `_gp` / cached GP values and can emit `bfd_reloc_dangerous` if `_gp` is missing.
- Format handling: custom `mips_ecoff_swap_reloc_in/out()` pack and unpack the compact ECOFF reloc bitfields; `mips_adjust_reloc_in()` sets howtos and adjusts GP-relative addends for internal relocs.
- Link-time behavior: `mips_relocate_section()` supports both relocatable and final links, converts external relocs to section relocs when possible, updates external reloc records in place, and applies special overflow checking for `MIPS_R_JMPADDR` upper-PC-bit rules.
- Risks: many hard assertions/`abort()`s on impossible section mappings or unexpected debugging-symbol cases; REFHI/REFLO pairing is delicate; GP-relative correctness depends on `_gp` discovery and cached ECOFF data.
- Study notes: this is the richest file in the set. Separate it into four topics: ECOFF swap layer, relocation howtos, HI/LO/GP special cases, and `ecoff_backend_data` assembly.
