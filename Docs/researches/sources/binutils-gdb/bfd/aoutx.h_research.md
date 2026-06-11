# Research: sources/binutils-gdb/bfd/aoutx.h

Source group: `group-000085-d45fae017cb6`
Grouped report: `Docs/researches/groups/group-000085-d45fae017cb6_research.md`

## `sources/binutils-gdb/bfd/aoutx.h`
- Purpose: semi-generic BFD backend for a.out, instantiated by wrappers like `aout32.c`/`aout64.c` via `ARCH_SIZE` and `NAME(...)`. It handles object recognition, header swapping, section layout, symbol/reloc translation, cached reads, and the a.out final link path.
- Important symbols/configuration:
  - Reloc model split between `howto_table_std[]` and `howto_table_ext[]`, selected by `obj_reloc_entry_size(abfd)` (`RELOC_STD_SIZE` vs `RELOC_EXT_SIZE`).
  - Header conversion: `NAME(aout, swap_exec_header_in/out)`.
  - Object setup: `some_aout_object_p`, `mkobject`, `make_sections`, `new_section_hook`.
  - Arch/machine mapping: `machine_type`, `set_arch_mach`; SPARC/MIPS force extended relocs.
  - Layout logic: `adjust_o_magic`, `adjust_n_magic`, `adjust_z_magic`, driven by `adata(abfd).magic`, `D_PAGED`, `WP_TEXT`, backend page/segment sizes, and possible `q_magic_format`.
  - Symbol path: `aout_get_external_symbols`, `translate_symbol_table`, `slurp_symbol_table`, `write_syms`, `find_nearest_line`.
  - Reloc path: `swap_{std,ext}_reloc_{in,out}`, `slurp_reloc_table`, `squirt_out_relocs`, `canonicalize_reloc`.
  - Link path: custom hash table creation, archive-member selection, `aout_link_input_section_{std,ext}`, `aout_link_write_symbols`, `final_link`.
- Dependencies: core BFD APIs (`bfd.h`, `bfdlink.h`, `libbfd.h`), a.out support headers (`libaout.h`, `aout64.h`, `stab_gnu.h`, `ar.h`), backend callbacks from `aout_backend_info(abfd)` for target-specific sizes, dynamic linking, and relocation behavior.
- Integration role: this is the shared implementation layer beneath target-specific a.out backends. Machine files provide policy and target vectors; this file provides most mechanics and assumes target code fills in format-specific addresses/file offsets and some dynamic-link hooks.
- Risks:
  - Heavy macro/template style (`NAME`, `HOWTO`, backend hooks) makes control flow hard to audit and easy to misconfigure.
  - Many endian/bitfield/manual offset operations in reloc and symbol conversion are correctness-critical.
  - Several bad-state paths still use `abort()`, so malformed or unsupported inputs can hard-fail instead of cleanly erroring.
  - Linker behavior intentionally tolerates some corrupt reloc/symbol cases by degrading to `N_ABS`, which aids inspection but can mask corruption or rewrite semantics.
  - Relocatable linking from non-a.out inputs is explicitly unsupported here.
- Study notes: start from `some_aout_object_p` for read/open flow, `adjust_sizes_and_vmas` for file layout, and `final_link` for write/link flow. Track how backend hooks alter defaults before assuming generic behavior.
