# Research: sources/binutils-gdb/bfd/arc-plt.def

Source group: `group-000085-d45fae017cb6`
Grouped report: `Docs/researches/groups/group-000085-d45fae017cb6_research.md`

## `sources/binutils-gdb/bfd/arc-plt.def`
- Purpose: X-macro data file defining ARC PLT templates and reloc patch metadata for four variants: `ELF_ARCV2_PIC`, `ELF_ARCV2_ABS`, `ELF_ARC_PIC`, and `ELF_ARC_ABS`.
- Important symbols/configuration:
  - `PLT_ENTRY(...)` encodes the shared PLT header stub.
  - `PLT_ELEM(...)` encodes one per-symbol PLT slot template.
  - `ENTRY_RELOC(...)` and `ELEM_RELOC(...)` declare patch sites with offset, width, mask, symbolic source (`SGOT`), relative/middle-endian flags, and addends.
  - Encodings differ between ARCv2 and older ARC, and between PIC and ABS modes.
- Dependencies: consumed by `arc-plt.h` through repeated macro redefinition passes. The symbolic flags (`SGOT`, `RELATIVE_INSN_32`, `MIDDLE_ENDIAN`) come from that header.
- Integration role: this file is pure declarative backend data. Actual code generation/patching logic lives elsewhere; this file provides the instruction halfwords and relocation descriptors those routines consume.
- Risks:
  - Offsets, masks, and halfword ordering are ABI-critical; one bad constant silently corrupts PLT/GOT behavior.
  - PIC vs ABS and ARCv2 vs legacy ARC variants are similar enough to invite accidental cross-edit mistakes.
  - `MIDDLE_ENDIAN` and relative-instruction flags imply nontrivial patch semantics; consumers must interpret them exactly.
- Study notes: compare the four variants side by side. The fastest way to understand the backend is to map each `ENTRY_RELOC`/`ELEM_RELOC` to the matching instruction word in the adjacent template.
