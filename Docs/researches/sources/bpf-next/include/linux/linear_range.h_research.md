# Research: sources/bpf-next/include/linux/linear_range.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/linear_range.h`
Declares a reusable selector-to-value range abstraction for drivers that map linear hardware register encodings to physical quantities. It defines `struct linear_range`, convenience macros, and helpers to count values, get values/selectors, and search across arrays of ranges.

Integration role is shared numeric translation logic, commonly for regulator/LED/PMIC drivers. Risk is callers misunderstanding the “within/low/high” selector search semantics; the header clearly separates exact-found vs nearest-within APIs.
