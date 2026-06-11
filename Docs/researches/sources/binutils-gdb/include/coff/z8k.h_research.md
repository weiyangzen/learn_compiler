# Research: sources/binutils-gdb/include/coff/z8k.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/coff/z8k.h`
- Purpose: COFF target description for Zilog Z800x variants, defining machine flags, magic, relocation record layout, and relocation numbers.
- Important symbols/configuration: `F_Z8001`/`F_Z8002` identify CPU mode, `F_MACHMASK` masks machine bits, `Z8KMAGIC`/`Z8KBADMAG`, `external_reloc` with explicit `r_offset`, and relocations such as `R_IMM16`, `R_REL16`, `R_CALLR`, `R_SEG`, `R_DISP7`.
- Dependencies: includes `coff/external.h`; COFF consumers use `RELOC` and `RELSZ`.
- Integration role: shared target header for BFD/assembler/linker code handling Z8K COFF objects, especially segmented-mode relocations.
- Risks: comment notes some relocations cannot encode the full offset in-instruction, so `r_offset` is semantically significant; CPU-mode flags in `f_flags` imply object compatibility checks must respect segmented vs non-segmented behavior.
- Study notes: the core distinction from Z80 is segmented-address support and extra nibble/displacement relocations. The `r_offset` field is the main format quirk to understand first.
