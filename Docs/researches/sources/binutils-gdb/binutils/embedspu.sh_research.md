# Research: sources/binutils-gdb/binutils/embedspu.sh

Source group: `group-000158-50a33aec1af6`
Grouped report: `Docs/researches/groups/group-000158-50a33aec1af6_research.md`

## `sources/binutils-gdb/binutils/embedspu.sh`
- Purpose: shell pipeline that embeds an SPU ELF executable into a generated PowerPC relocatable object containing the image, relocation fixups, and a `spe_program_handle`.
- Important symbols/config: positional args `symbol_name input output`, GCC-style `FLAGS`, helper discovery via `find_prog`, validation via `readelf`, and generated symbols `__speelf__`, `__spetoe__`, `${SYMBOL}`, `${SYMBOL}_*`.
- Dependencies: `/bin/sh`, `dirname`, `sed`, `which`, `readelf`, `grep`, `sort`, `awk`, and a PowerPC-capable `gcc`/`xgcc`; relies on SPU section names like `.toe` and `._ea`, and SPU relocation names `R_SPU_PPU32/64`.
- Integration role: bridges SPU executables into PPC host builds by emitting inline assembler that `.incbin`s the SPU ELF and synthesizes PPC relocations/lookup tables for `_EAR_` and `_SPUEAR_` conventions.
- Risks: parsing is tightly coupled to `readelf` textual output formats and section naming; quoting is minimal, so unusual filenames/symbol names can break shell or assembler generation; failures often surface as generated `#error` directives rather than early shell validation.
- Study notes: `_EAR_` symbols in `.toe` become entries in `.data.spetoe`; `_EAR_` symbols elsewhere emit direct `.reloc`; section choice for embedded image changes based on `._ea` presence and PIC/PIE with relocations.
