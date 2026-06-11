# Research: sources/binutils-gdb/gold/testsuite/keep_text_section_prefix.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/keep_text_section_prefix.sh`
Purpose: validates both section ordering and symbol ordering for prefixed text sections. It checks readelf output contains `.text.hot .text .text.startup .text.exit .text.unlikely` and nm output orders the `*_foo` symbols accordingly; integration is a readelf/nm oracle for linker text-layout policy. Risk/study: assumes that address order mirrors section grouping without intervening unrelated symbols.
