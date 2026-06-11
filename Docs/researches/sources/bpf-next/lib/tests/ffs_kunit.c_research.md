# Research: sources/bpf-next/lib/tests/ffs_kunit.c

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/tests/ffs_kunit.c`
- Purpose: broad KUnit regression suite for bit-scan helpers: `ffs`, `fls`, `__ffs`, `__fls`, `fls64`, `__ffs64`, and `ffz`.
- Important symbols/config: table-driven cases for 32-bit and 64-bit patterns plus relationship validators that assert invariants like `ffs(x) == __ffs(x) + 1` for nonzero inputs. `CREATE_WRAPPER()` builds compile-time tests for `__attribute_const__`.
- Dependencies: `<linux/bitops.h>`, KUnit, `BUILD_BUG_ON`, and barrier helpers.
- Integration role: checks exact outputs on edge patterns, cross-validates related APIs mathematically, and guards optimization attributes that affect compile-time constant folding.
- Risks: zero-input behavior for `__ffs/__fls/__ffs64` is intentionally skipped because it is undefined; some expectations around plain-width constants are architecture-width sensitive but the file keeps those checks explicit.
- Study notes: this is half functional suite, half compiler-contract suite; the attribute-const test is there to catch optimizer regressions, not runtime bit math bugs.
