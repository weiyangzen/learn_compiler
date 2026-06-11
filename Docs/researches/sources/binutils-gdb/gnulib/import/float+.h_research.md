# Research: sources/binutils-gdb/gnulib/import/float+.h

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/float+.h`
Purpose: supplementary compile-time facts about floating-point layouts. It derives mantissa bits, exponent bits, packed byte sizes, and compile-time validation arrays.

Important symbols: `FLT_MANT_BIT`, `DBL_EXP_BIT`, `LDBL_TOTAL_BIT`, `SIZEOF_LDBL`, `verify_sizeof_*`. The exponent bit count is computed via macro cascades from exponent-range masks.

Dependencies: `<float.h>`, `<limits.h>`. Integration role is low-level floating-format introspection for code that needs binary layout assumptions beyond standard `<float.h>`.

Risks/study notes: heavily assumes mainstream radix values (`2`, `4`, `16`). Long-double padding vs logical payload size is explicitly handled, which matters for ABI-sensitive code.
