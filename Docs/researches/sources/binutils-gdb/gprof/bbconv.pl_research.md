# Research: sources/binutils-gdb/gprof/bbconv.pl

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/bbconv.pl`
- Purpose: Perl converter from textual `bb.out`-style reports to binary `gmon` basic-block records.
- Important symbols/config: writes a new-style header with `pack("A4Ix12", "gmon", 1)`, emits tag `2`, tracks `$blockcount`, and parses header/data lines via regexes.
- Dependencies/integration: acts as tooling around `gprof` input generation rather than core runtime code; output is meant to be consumable by the normal `gprof` reader.
- Risks/study notes: `pack("I")` uses native Perl integer size/endian, so output is host-format dependent; regexes assume a specific textual report format; miscounts are only warned to `STDERR`, not fatal.
