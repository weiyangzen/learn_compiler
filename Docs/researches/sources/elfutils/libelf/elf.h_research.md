# Research: sources/elfutils/libelf/elf.h

Source group: `group-004715-a1382ce568be`
Grouped report: `Docs/researches/groups/group-004715-a1382ce568be_research.md`

## `sources/elfutils/libelf/elf.h`
Purpose: public ELF ABI definition header providing core types, file/section/program header structs, symbol/relocation macros, dynamic table tags, note formats, and a very large set of machine-specific constants.

Important symbols/configuration:
- Fundamental typedef families: `Elf32_*` / `Elf64_*`.
- Core structs: `Elf{32,64}_Ehdr`, `Shdr`, `Phdr`, `Sym`, `Rel`, `Rela`, `Dyn`, versioning structs, auxv structs, note headers, compression headers.
- Field extraction/packing macros: `ELF{32,64}_ST_*`, `ELF{32,64}_R_*`, `ELF{32,64}_M_*`.
- Global ELF constants: `EI_*`, `ELFCLASS*`, `ELFDATA*`, `ET_*`, `EM_*`, `SHT_*`, `SHF_*`, `PT_*`, `DT_*`, `NT_*`, `AT_*`.
- The visible subset includes extensive per-architecture relocations/flags for Hexagon, m68k, i386, SPARC, MIPS, HPPA, Alpha, PPC, ARM/AArch64, x86-64, RISC-V, LoongArch, ARC, and more.

Dependencies:
- Only depends on `<stdint.h>` in this file.
- Serves as the base contract for the rest of libelf and any ELF-parsing/writing code.

Integration role:
- Canonical layout source for all file-format parsing and serialization paths.
- ABI/binary-tooling critical: structure sizes, field order, and constant values must match external ELF consumers and producers.

Risks:
- Any accidental value/layout change is ABI-breaking and corrupts interoperability.
- Architecture-specific blocks are easy to desynchronize from evolving psABI specs.
- Consumers must handle class/endianness differences correctly; this header only defines shapes and constants.

Study notes:
- The file mixes generic ELF core with GNU/Solaris/Linux extensions and many processor supplements.
- For libelf internals, this is the raw schema; behavior comes from surrounding code such as converters/loaders.
