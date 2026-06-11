# Research: sources/bpf-next/security/landlock/common.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/common.h`
Purpose: tiny shared header for Landlock-wide naming/logging helpers. Important symbols: `LANDLOCK_NAME`, `pr_fmt`, and `BIT_INDEX(bit)` implemented as `HWEIGHT(bit - 1)` for one-hot access constants. Dependencies: none beyond macro users. Integration role: standardizes printk prefixing and bit-to-index conversion used in audit string tables and tests. Risks/study notes: `BIT_INDEX` assumes single-bit values; misuse with multi-bit masks would silently miscompute indices.
