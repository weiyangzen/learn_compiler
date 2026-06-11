# Research: sources/bpf-next/lib/ucmpdi2.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/ucmpdi2.c`
Purpose: provides `__ucmpdi2`, a libgcc-style helper for comparing 64-bit unsigned integers on targets that need compiler runtime support. It returns tri-state values rather than a boolean.

Important symbols/config: `DWunion` from `<linux/libgcc.h>` is used to split high/low words; return values are `0` for `<`, `2` for `>`, and `1` for `==`. The symbol is marked `notrace` and exported.

Dependencies/integration: this is compiler-runtime plumbing, not a general library API. It satisfies ABI expectations for generated code that references `__ucmpdi2`.

Risks/study notes: callers must know the libgcc return convention; it is not the usual `strcmp`-style negative/zero/positive. Endianness/word layout are abstracted by `DWunion`, so correctness depends on that header contract.
