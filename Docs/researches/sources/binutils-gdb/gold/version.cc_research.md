# Research: sources/binutils-gdb/gold/version.cc

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/version.cc`
- Purpose: prints gold’s version banner and exposes the version string.
- Important symbols/configuration: `static const char* version_string = "1.16"`, `print_version(bool print_short)`, `get_version_string()`.
- Dependencies: `../bfd/bfdver.h` for `BFD_VERSION_STRING`, C stdio, and `std::string`.
- Integration role: CLI/reporting support, formatting output as `GNU gold (<bfd version>) <gold version>`.
- Risks: `version_string` is manually maintained despite the comment saying it should eventually come from `configure.ac`; easy place for stale releases.
- Study notes: it strips surrounding parentheses from `BFD_VERSION_STRING` before printing.
