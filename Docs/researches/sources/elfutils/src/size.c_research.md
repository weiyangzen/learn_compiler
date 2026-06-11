# Research: sources/elfutils/src/size.c

Source group: `group-004720-4dd92a059c80`
Grouped report: `Docs/researches/groups/group-004720-4dd92a059c80_research.md`

## `sources/elfutils/src/size.c`
- Purpose: implements an `eu-size`-style CLI that opens ELF files or archives, classifies them with `libelf`, and prints size summaries in BSD, SysV, one-line SysV, or load-segment form.
- Important symbols/configuration: global `format` and `radix` enums drive output mode; `length_map[ELFCLASS][radix]` sets numeric field widths; `totals`, `totals_class`, and the `total_*size` accumulators support BSD totals; `parse_opt()` maps `--format`, `--radix`, `-F`, `-f`, and `-t`.
- Dependencies: `argp` for CLI parsing; `libelf`/`gelf` for section/program-header access; `system.h`/`printversion.h` for error/reporting/version hooks; archive traversal uses `elf_begin`/`elf_next` recursion.
- Integration role: `process_file()` dispatches to `handle_elf()` or `handle_ar()`; `show_bsd()`, `show_sysv()`, `show_sysv_one_line()`, and `show_segments()` are pure presentation layers over section/segment iteration.
- Risks: BSD header widths are fixed by the first ELF seen via `print_header()` and may misalign later mixed-class inputs; BSD classification is heuristic (`!SHF_WRITE` => text, writable `SHT_NOBITS` => bss, else data), so section semantics beyond those flags are ignored; one-line/segment modes print no filename, which reduces traceability for multi-file runs.
- Study notes: archive member names are flattened as `prefix:member`; only `SHF_ALLOC` sections contribute to SysV/BSD output; `show_segments()` sums only `PT_LOAD.p_memsz`, not file sizes.
