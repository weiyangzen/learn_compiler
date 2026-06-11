# Research: sources/bpf-next/tools/power/cpupower/utils/helpers/bitmask.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/helpers/bitmask.c`
Implements a small userspace bitmask library used for CPU selection and online/offline tracking. Important symbols are allocation/free, bit setters/getters, list parsing (`bitmask_parselist` supports ranges and strides like `0-7:2`), and list formatting (`bitmask_displaylist`). Dependencies are only libc. Integration role is foundational infrastructure across almost every cpupower command. Risks: many operations are O(n) over CPU count, parser style uses assignment in loop conditions, and `bitmask_free`’s dead-pointer tripwire is diagnostic only.
