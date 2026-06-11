# Research: sources/binutils-gdb/gas/config/tc-mmix.h

Source group: `group-000190-1ff4957f0655`
Grouped report: `Docs/researches/groups/group-000190-1ff4957f0655_research.md`

## `sources/binutils-gdb/gas/config/tc-mmix.h`
- Purpose: MMIX target hook header that binds GAS generic hooks to the MMIX backend and enables MMIX/mmixal-specific parsing behavior.
- Important configuration: target is fixed to `elf64-mmix`, `bfd_arch_mmix`, big-endian; registers `:` and `@` as symbol syntax features; enables labels without colons, working `.word`, generic relax-table use, custom frag type storage, global register symbols, and one-byte DWARF line minimum instruction length.
- Important hook mappings: `md_start_line_hook -> mmix_handle_mmixal`, `md_begin`, `md_finish`, `md_relax_frag`, `tc_adjust_symtab`, `tc_frob_file_before_fix`, `md_elf_section_change_hook`, `md_do_align`, `TC_FORCE_RELOCATION`, and `MD_PCREL_FROM_SECTION`. `md_parse_name` and `md_operand` are central to mmixal predefined symbols, `@` current-location syntax, hex `#` constants, and special fb-label parsing.
- Dependencies/integration: closely couples parser internals to `tc-mmix.c` helpers (`mmix_parse_predefined_name`, `mmix_prefix_name`, `mmix_fb_label`, `mmix_assemble_return_nonzero`). It also extends GAS symbol and segment storage through `TC_SYMFIELD_TYPE` and `TC_SEGMENT_INFO_TYPE`.
- Risks: this header encodes a lot of target behavior in macros rather than functions, so parser semantics depend on compile-time expansion order; the `tc_frob_symbol` globalization logic and symbol canonicalization rules are easy to misread because register-section symbols are treated specially.
- Study notes: read this header alongside `tc-mmix.c`; most “why does GAS do that?” questions come from these macro overrides rather than the C bodies alone.
