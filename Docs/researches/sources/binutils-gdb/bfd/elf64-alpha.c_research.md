# Research: sources/binutils-gdb/bfd/elf64-alpha.c

Source group: `group-000122-5b1d56fe730d`
Grouped report: `Docs/researches/groups/group-000122-5b1d56fe730d_research.md`

## `sources/binutils-gdb/bfd/elf64-alpha.c`
- Purpose: full Alpha 64-bit ELF backend, including relocations, GOT/PLT management, TLS handling, linker relaxation, ECOFF `.mdebug` interop, and a FreeBSD-flavored variant.
- Important symbols/configuration: large relocation ABI table `elf64_alpha_howto_table`; BFD-to-ELF relocation map `elf64_alpha_reloc_map`; Alpha-specific linker/object state in `alpha_elf_got_entry`, `alpha_elf_reloc_entry`, `alpha_elf_link_hash_entry`, `alpha_elf_link_hash_table`, and `alpha_elf_obj_tdata`. `elf64_alpha_use_secureplt` globally selects old vs secure PLT layouts.
- Dependencies: heavy use of generic ELF linker infrastructure plus Alpha ABI constants from `elf/alpha.h`; also depends on ECOFF swap/debug code (`ecoff-bfd.h`, `libecoff.h`, `ecoffswap.h`) to support `.mdebug`.
- Integration role: `elf64_alpha_check_relocs`, GOT/PLT sizing helpers, `elf64_alpha_relax_section`, and `elf64_alpha_relocate_section` implement the linker pipeline. `elf64_alpha_final_link` additionally merges ECOFF debug data and writes non-dynobj GOT subsegments. The tail of the file re-instantiates the target for FreeBSD by overriding OSABI header init.
- Risks: stateful GOT merging and `use_count`/`reloc_done` bookkeeping are intricate and easy to break; many paths rely on `BFD_ASSERT` or `abort()` for invariants; several policies are section-name hacks (`.mdebug`, `.sdata`, `.sbss`, `.lit4`, `.lit8`); relaxation is multi-pass and mutates both instructions and relocation streams, so ordering assumptions are critical.
- Study notes: key Alpha-specific themes are multi-subsection GOTs, PLT entries keyed off surviving `R_ALPHA_LITERAL` uses, and aggressive relaxation of literal/TLS call sequences. Debug support is unusual because it preserves and re-emits ECOFF metadata inside ELF.
