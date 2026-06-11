# Research: sources/elfutils/tests/run-readelf-r-manyfuncs.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-r-manyfuncs.sh`
- Purpose: smoke test for `readelf -r` on an object with more than 64K functions/sections.
- Important mechanics: runs `readelf -r` repeatedly on `manyfuncs.o` and greps for relocation targets `.y00000`, `.z00000`, `.y77777`, `.z77777`; comments explain this forces `elf_scnshndx` usage for large section indices.
- Dependencies: `test-subr.sh`, `${abs_top_builddir}/tests/manyfuncs.o`, shell `grep`, `readelf`.
- Integration role: validates section-symbol relocation name resolution when section indexes overflow the normal 16-bit field and require extended-section-index handling.
- Risks: only proves presence of a few representative names, not full relocation-table correctness; failures are binary yes/no with little diagnostic detail.
- Study notes: this is one of the few tests explicitly targeting ELF extended-section-index plumbing rather than DWARF decoding.
