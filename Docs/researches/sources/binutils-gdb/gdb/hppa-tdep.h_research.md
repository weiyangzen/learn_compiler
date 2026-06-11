# Research: sources/binutils-gdb/gdb/hppa-tdep.h

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/hppa-tdep.h`
- Purpose: shared HPPA target header defining register numbering, `gdbarch` tdep state, unwind-table structures, stub type tags, and exported helper prototypes.
- Important symbols: `enum hppa_regnum` is the canonical regnum map used across native/tdep files; `hppa_gdbarch_tdep` carries address size, ELF flag, GP/trampoline/unwind-adjust/solib hooks; `unwind_table_entry` models internalized PA unwind descriptors plus synthetic stub metadata.
- Dependencies/integration: included by all HPPA native and OSABI files; the function pointers in `hppa_gdbarch_tdep` are the extension seam used by Linux/BSD/HP-UX style overlays.
- Risks: the bitfield layout in `unwind_table_entry` is interpretation logic, not raw file layout, so any mismatch with producer formats would affect all unwinding.
- Study notes: this header is the HPPA contract surface; understanding it makes the Linux/BSD overlays much easier to follow.
