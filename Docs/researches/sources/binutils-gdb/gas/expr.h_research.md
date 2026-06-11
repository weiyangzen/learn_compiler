# Research: sources/binutils-gdb/gas/expr.h

Source group: `group-000209-4a0ea0469bdb`
Grouped report: `Docs/researches/groups/group-000209-4a0ea0469bdb_research.md`

## `sources/binutils-gdb/gas/expr.h`
- Purpose: type and API definition for GAS expressions.
- Important symbols/configuration: `operatorT` enumerates every expression form, including parser operators and machine-dependent operator slots `O_md1..O_md32`. `expressionS` stores up to two symbols, one numeric addend, expression kind, unsigned/extrabit metadata, and a machine-dependent field `X_md`. `expr_mode` controls normal, deferred, and eager evaluation.
- Dependencies: relies on GAS scalar types (`offsetT`, `segT`, `symbolS`, floating/bignum types). Comments explicitly require `operatorT` ordering to stay synchronized with `op_rank` in `expr.c`.
- Integration role: shared contract between parser, emitters, reloc code, and target backends that inspect or construct expressions.
- Risks: `X_unsigned` is documented as not being set reliably in all cases. The enum-to-parser-table lockstep is fragile. `O_big` values depend on external scratch buffers rather than self-contained storage.
- Study notes: read the comments around `O_big`, `X_extrabit`, and `expr_mode`; they explain many non-obvious behaviors in `expr.c`.
