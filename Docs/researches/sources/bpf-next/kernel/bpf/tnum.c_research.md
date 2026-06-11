# Research: sources/bpf-next/kernel/bpf/tnum.c

Source group: `group-003906-cddbd45d4567`
Grouped report: `Docs/researches/groups/group-003906-cddbd45d4567_research.md`

## `sources/bpf-next/kernel/bpf/tnum.c`
- Purpose: implements tristate-number (`tnum`) arithmetic used by the verifier to track partially known scalar bit patterns.
- Important symbols: constructors `tnum_const`, `tnum_unknown`, `tnum_range`; arithmetic/logical transforms `tnum_add/sub/neg/and/or/xor/mul`; set-like relations `tnum_overlap/intersect/union/in`; bit-width helpers `tnum_cast/subreg/clear_subreg/with_subreg`; formatting `tnum_sbin`; endian helpers `tnum_bswap*`; progression helper `tnum_step`.
- Semantics: a `tnum` is `{ value, mask }`, where `mask` bits are unknown and `value` stores known ones. Operations overapproximate possible concrete results while preserving as much bit knowledge as possible.
- Dependencies/integration: pure helper module with minimal kernel dependencies (`fls64`, byte-swap helpers). Its consumers are verifier range/value analysis paths, not shown here.
- Risks: correctness is mathematical, not infrastructural. Any bug here silently weakens or unsoundly strengthens verifier reasoning. `tnum_mul()` and `tnum_step()` are especially worth close study because they encode nontrivial overapproximation logic.
- Study notes: `tnum_union()` is intentionally a superset, not exact set union. `tnum_step()` is a useful advanced helper for enumerating the next concrete member inside a tnum-defined set.
