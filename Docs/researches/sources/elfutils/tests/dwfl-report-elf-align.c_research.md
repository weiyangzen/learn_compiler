# Research: sources/elfutils/tests/dwfl-report-elf-align.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/dwfl-report-elf-align.c`
Purpose: regression for incorrect base alignment in `dwfl_report_elf`. Important symbols: parsing `base` and `funcaddr`, `dwfl_report_elf`, `dwfl_addrmodule`, `dwfl_module_addrname`. Dependencies/integration: offline ELF reporting and a known symbol name supplied on the command line. Study note: this verifies address normalization against a real ELF image.
