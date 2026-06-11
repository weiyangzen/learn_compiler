# Research: sources/elfutils/tests/run-readelf-str.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-str.sh`
Purpose: validates `readelf --debug-dump=str` on split DWARF `.dwo` inputs for both DWARF4 GNU DebugFission and DWARF5 real `str_offsets` headers. Key configuration: `--dwarf-skeleton testfile-splitdwarf-{4,5}` is passed to suppress warnings while dumping `testfile-hello*.dwo` and `testfile-world*.dwo`; golden output checks both `.debug_str_offsets.dwo` and `.debug_str.dwo`. Dependencies are split-DWARF fixtures and `readelf`. Integration role: confirms string-table parsing across versioned formats and detached-unit workflows. Risks/study notes: offsets, compiler producer strings, and paths are fixture-specific; this is sensitive to DWARF header-layout regressions.
