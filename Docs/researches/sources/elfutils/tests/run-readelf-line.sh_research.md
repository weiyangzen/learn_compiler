# Research: sources/elfutils/tests/run-readelf-line.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-line.sh`
- Purpose: broad line-table regression suite for `readelf --debug-dump=line` and `--debug-dump=decodedline` over DWARF2, DWARF4, DWARF5, multiple CUs, and a PPC64 case with `Min instruction length > 1`.
- Important mechanics: checks raw opcode streams, decoded file/directory tables, discriminator handling, prologue-end markers, and the structural differences between DWARF4 and DWARF5 line table headers.
- Dependencies: `test-subr.sh`, several prebuilt binaries (`testfilefoobarbaz`, `testfile-ppc64-min-instr`, `testfile-dwarf-4`, `testfile-dwarf-5`), `readelf`.
- Integration role: covers both parser layers: low-level statement decoding and higher-level pretty-printing of line rows across versions and architectures.
- Risks: very brittle because it embeds exact offsets, CU ids, absolute source paths, and instruction addresses; any fixture rebuild with a different compiler can invalidate large blocks.
- Study notes: the long DWARF4 vs DWARF5 comparison is especially useful for understanding what changed in v5: directory/file tables become typed tables, while the executed line program stays effectively the same.
