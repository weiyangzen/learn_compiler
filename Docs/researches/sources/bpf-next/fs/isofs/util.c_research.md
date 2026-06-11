# Research: sources/bpf-next/fs/isofs/util.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/util.c`
Purpose: converts ISO9660 / High Sierra timestamps to kernel `timespec64`. Important symbols: `iso_date()`, `ISO_DATE_HIGH_SIERRA`, `ISO_DATE_LONG_FORM`. Dependencies/integration: used by inode and Rock Ridge timestamp parsing. Risks/study notes: timezone offset is sanity-checked to ±13 hours because media can encode bogus values; long-form timestamps include centiseconds, while High Sierra omits timezone entirely.
