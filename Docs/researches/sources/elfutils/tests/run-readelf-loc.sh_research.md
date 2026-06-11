# Research: sources/elfutils/tests/run-readelf-loc.sh

Source group: `group-004728-b4646ff000cc`
Grouped report: `Docs/researches/groups/group-004728-b4646ff000cc_research.md`

## `sources/elfutils/tests/run-readelf-loc.sh`
- Purpose: extensive coverage for `readelf --debug-dump=loc` over classic `.debug_loc`, DWARF5 `.debug_loclists`, split DWARF/DWO variants, GNU DebugFission, and a partial split/non-split mixed case.
- Important mechanics: exercises normal processed output, `-N` no-symbol resolution, `-U` raw output, DWARF4 `GNU_entry_value`, DWARF5 `entry_value`, `addrx`, `startx_length`, `offset_pair`, and list offset tables in `.dwo`.
- Dependencies: `test-subr.sh`, many prebuilt fixtures (`testfileloc`, `testfile-dwarf-4/5`, splitdwarf files, DWO files), `readelf`.
- Integration role: this is a core DWARF location-list regression suite; it validates both address interpretation and expression pretty-printing across on-disk formats.
- Risks: complex and fixture-heavy; failures may come from list header decoding, skeleton/DWO address-base linkage, or expression formatting, so triage can be noisy. Output is highly version/producer sensitive.
- Study notes: the script doubles as a format tutorial: compare the same semantic locations across DWARF4, DWARF5, and GNU split-dwarf encodings to see exactly what changed.
