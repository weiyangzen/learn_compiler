# Research: sources/flex/src/tblcmp.c

## Purpose
This file implements the table-compaction heuristics used after DFA construction. It decides how DFA transition tables are packed into `base/def/nxt/chk` form, manages proto/template reuse, and supports full-speed table placement for alternate generation modes.

## Important APIs/Data Structures
- Main compaction/placement routines:
  - `bldtbl`
  - `cmptmps`
  - `mkentry`
  - `mk1tbl`
  - `place_state`
  - `find_table_space`
- Proto/template support:
  - `mkprot`
  - `mktemplate`
  - `mv2front`
  - `tbldiff`
- Table initialization and growth:
  - `inittbl`
  - `mkdeftbl`
  - `expand_nxt_chk`
  - `stack1`
- Shared tables and queues:
  - `nxt`, `chk`, `base`, `def`, `tnxt`
  - proto queue arrays `protprev`, `protnext`, `prottbl`, `protcomst`, `protsave`

## Control Flow
1. `inittbl()` zeroes the packed table arrays and initializes optional meta-equivalence structures.
2. For compressed-table generation, `bldtbl()` compares each DFA state against saved protos/templates, computes differences with `tbldiff()`, and either reuses a proto, creates a new proto, or creates a template.
3. `mkentry()` places state differences into the packed `nxt/chk` arrays and sets `base/def` links.
4. `cmptmps()` finalizes template entries, optionally collapsing template equivalence classes when meta-ECS are enabled.
5. For full-speed tables, `place_state()` and `find_table_space()` manage dense placement rather than proto-based compression.
6. `mkdeftbl()` builds the jam/default state and reserves end-of-buffer entries.

## Dependencies
- Includes `flexdef.h`.
- Relies on DFA state data, equivalence classes, and global control flags such as `ctrl.usemecs`.
- Feeds compacted tables into later code-generation or serialization stages.

## Integration Points
- Sits between DFA construction and final table emission.
- Works closely with generator globals initialized in `main.c` and populated by automata construction code outside this file.
- Its output tables are consumed by both text emitters and the external table serializer.

## Risks
- The compaction logic is heuristic-heavy and dense with global mutable state, making regressions hard to localize.
- Negative or miscomputed base addresses would produce runtime-invalid scanners, so placement math is safety-critical.
- Template/proto queue behavior depends on several percentage thresholds; changing one heuristic can alter code size, speed, and correctness-sensitive assumptions together.

## Test/Build Signals
- Performance-report and table-options tests are the most direct signals because they stress compression modes and heuristics.
- Regressions can also surface as generated-scanner runtime failures even when parser and DFA construction succeed.
