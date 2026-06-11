# Research: sources/bpf-next/include/linux/tnum.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/tnum.h`
- Purpose: tracked-number abstract domain API used to model partially-known bit patterns.
- Important symbols: `struct tnum { value, mask; }`, constructors `tnum_const`, `tnum_unknown`, `tnum_range`, arithmetic/bitwise transforms, set relations `tnum_overlap`, `tnum_intersect`, `tnum_union`, alignment/subset helpers, formatting functions, subregister helpers, `tnum_step()`.
- Dependencies: integer types only.
- Integration role: verifier-style analyses can propagate uncertainty through arithmetic while retaining bit-level facts.
- Risks/study notes: comments warn that `tnum_range()` can overapproximate significantly; that matters when using `tnum_in()` or reasoning about tight numeric bounds. This is an abstract interpretation interface, so precision tradeoffs are deliberate.
