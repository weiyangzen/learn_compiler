# Research: sources/flex/src/gen.c

## Purpose
This file turns the completed automaton and table state into emitted scanner tables and M4 hook definitions. It is the main code-generation backend for flex after DFA construction is complete.

## Important APIs/data structures
- Public helper in this subset: `make_tables()`.
- Table builders/emitters: `mkeoltbl`, `geneoltbl`, `mkctbl`, `genctbl`, `mkssltbl`, `mkecstbl`, `genecs`, `mkftbl`, `genftbl`, and `gentabs`.
- Visibility helpers: `visible_define`, `visible_define_str`, and `visible_define_int`.
- Uses `struct yytbl_data` and packing decisions from `optimize_pack()`.

## Control flow
- `make_tables()` selects one of three major emission strategies: full-speed, full-table, or compressed-table generation.
- It emits M4 definitions for table sizes/types/bodies, optionally writes compressed external table files, and records footprint diagnostics.
- It then emits mode-control defines such as backing-up and NUL-transition requirements, plus optional end-of-line tables for `yylineno`.
- Lower-level helpers transform in-memory arrays like `chk`, `nxt`, `base`, and `rule_has_nl` into serialized output forms.

## Dependencies
- Depends on `flexdef.h`, `tables.h`, global automaton arrays, and output helpers like `outn`, `out_str`, `comment`, and `yytbl_data_*`.

## Integration points
- Consumes DFA/table state prepared by `dfa.c` and related modules.
- Feeds the output/filter pipeline managed by `filter.c`.
- Supports both inline generated tables and external compressed table files.

## Risks
- The number of mode-dependent table formats is high, so regressions can hide in rarely used combinations.
- Packing-width choices and footprint accounting assume certain integer-size relationships.
- Generation is tightly coupled to skeleton M4 hooks; drift between generator and skeletons would break output.

## Test/build signals
- The dense use of `M4_HOOK_*` defines shows that flex’s emitted scanner is effectively parameterized template expansion.
- Comments and diagnostics around footprint and backing-up indicate performance transparency is a goal of the backend.
