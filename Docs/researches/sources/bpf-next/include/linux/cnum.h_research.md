# Research: sources/bpf-next/include/linux/cnum.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/cnum.h`
- Purpose: circular-number range abstraction for 32-bit and 64-bit integer domains, representing signed and unsigned ranges uniformly on a wraparound ring.
- Important symbols/configuration: `struct cnum32`/`cnum64` store `base` and `size` of a clockwise arc; macros define unbounded and empty ranges; APIs construct from signed/unsigned ranges, query min/max, intersect, test membership/const/empty/subset, add, negate, and convert 64-bit to 32-bit forms.
- Dependencies: only `<linux/types.h>`.
- Integration role: gives kernel code a compact way to reason about wraparound integer constraints without splitting logic into signed and unsigned special cases.
- Risks: semantics are non-obvious: `size` excludes `base`, and full-range representation is encoded specially to avoid overflow. Callers that assume linear intervals will mis-handle wraparound cases.
- Study notes: the header comment is the main conceptual guide. This looks like a recent generic math utility and may be used in verifier/range-analysis style code.
