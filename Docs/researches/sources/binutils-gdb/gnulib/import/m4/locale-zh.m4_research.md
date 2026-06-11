# Research: sources/binutils-gdb/gnulib/import/m4/locale-zh.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/locale-zh.m4`
Purpose: finds a Chinese locale using GB18030 rather than GB2312/GBK/UTF-8. Important output is `LOCALE_ZH_CN`; dependencies include host canonicalization, `AM_LANGINFO_CODESET`, and runtime checks on month-name bytes plus `mblen` behavior for a characteristic GB18030 sequence. Integration role: locale-test configuration only. Risks/study notes: Solaris 8 is hard-disabled due to known broken Chinese locales, and link failure for `mblen` is treated as “no locale support at all.”
