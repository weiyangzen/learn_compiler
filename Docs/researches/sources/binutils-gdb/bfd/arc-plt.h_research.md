# Research: sources/binutils-gdb/bfd/arc-plt.h

Source group: `group-000085-d45fae017cb6`
Grouped report: `Docs/researches/groups/group-000085-d45fae017cb6_research.md`

## `sources/binutils-gdb/bfd/arc-plt.h`
- Purpose: turns `arc-plt.def` into concrete ARC PLT data structures via multi-pass X-macro expansion.
- Important symbols/configuration:
  - `enum plt_reloc_symbol` defines patch semantics: `SGOT`, `RELATIVE`, `RELATIVE_INSN_32`, `RELATIVE_INSN_24`, `MIDDLE_ENDIAN`.
  - Helper macros: `IS_RELATIVE`, `IS_INSN_32`, `IS_INSN_24`, `IS_MIDDLE_ENDIAN`, `SYM_ONLY`.
  - `struct plt_reloc` describes one patch location.
  - `enum plt_types_enum` is generated from `arc-plt.def`.
  - For each PLT type, the header generates:
    - `NAME##_plt_entry[]`
    - `NAME##_plt_entry_relocs[]`
    - `NAME##_plt_elem[]`
    - `NAME##_plt_elem_relocs[]`
  - `plt_versions[PLT_MAX]` ties those arrays together in `struct plt_version_t`.
- Dependencies: requires standard integer types plus BFD types like `bfd_vma`, and depends entirely on `arc-plt.def` being well-formed.
- Integration role: provides the canonical in-memory PLT template catalog for ARC backends. Consumers select a `plt_versions[...]` entry and then copy/patch the chosen template into output sections.
- Risks:
  - This header defines storage, not just declarations. It must be included with care or only from one translation unit to avoid multiple-definition problems.
  - Because the same `.def` file is expanded several times under different macro meanings, edits are high leverage and easy to break in subtle ways.
  - Template sizes are derived from C array layout of `uint16_t` halfwords; any consumer that assumes byte/instruction counts incorrectly can mispatch output.
- Study notes: read it as a generator, not a normal header. The key mental model is “`arc-plt.def` is the single source of truth; `arc-plt.h` materializes enums, instruction blobs, reloc tables, and the final lookup table from it.”
