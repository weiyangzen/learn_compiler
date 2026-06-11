# Research: sources/bpf-next/kernel/bpf/cnum_defs.h

Source group: `group-003901-5f14c9575b43`
Grouped report: `Docs/researches/groups/group-003901-5f14c9575b43_research.md`

## `sources/bpf-next/kernel/bpf/cnum_defs.h`
- Purpose: macro-template that generates `cnum32_*` and `cnum64_*` operations from one implementation by parameterizing width `T`.
- Important symbols/configuration: macro aliases (`cnum_t`, `ut`, `st`, `UT_MAX`, `FN(name)`, etc.) map generic code to width-specific symbols; header requires `T` to be predefined and includes `linux/cnum.h`, `minmax`, and compiler/kernel helpers.
- Generated operations: range constructors `from_urange`/`from_srange`; predicates such as `urange_overflow`, `srange_overflow`, `is_empty`, `contains`, `is_const`, `is_subset`; queries `umin/umax/smin/smax`; mutators/ops `intersect`, `intersect_with_*`, `normalize`, `add`, and `negate`.
- Semantics: cnums represent circular arcs rather than plain intervals, so wraparound is first-class; `intersect()` may over-approximate when the true intersection has two disjoint arcs, returning the smaller input cnum; `normalize()` canonicalizes some full-range encodings.
- Risks/study notes: correctness depends on unsigned wraparound behavior and on the “circular arc” interpretation; many functions intentionally treat overflow-crossing ranges as unbounded in signed/unsigned query helpers.
