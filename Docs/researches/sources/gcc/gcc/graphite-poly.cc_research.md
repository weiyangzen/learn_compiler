# Research: sources/gcc/gcc/graphite-poly.cc

## Purpose
This file implements Graphite's core polyhedral object lifecycle and debug-printing utilities. It allocates and frees SCoPs, polyhedral basic blocks, and polyhedral data references, and provides dump helpers for iteration domains, data references, schedules, ASTs, and ISL objects.

## Important APIs/Data Structures
- Constructors/destructors:
  - `new_poly_dr`
  - `new_poly_bb`
  - `new_gimple_poly_bb`
  - `new_scop`
  - `free_scop`
- Printing/debug APIs:
  - `print_pdr`, `print_pdrs`
  - `print_pbb_domain`, `print_pbb`
  - `print_scop_context`, `print_scop_params`, `print_scop`
  - `print_isl_set/map/union_map/aff/constraint/schedule/ast`
  - matching `debug_*` wrappers
- Shared global: `extern isl_ctx *the_isl_ctx`, used by ISL printers.
- Data structures come from `graphite.h`: `poly_dr`, `poly_bb`, `scop`, `gimple_poly_bb`.

## Control Flow
Most functions are object-management helpers rather than a pass pipeline. `new_scop` creates a SESE-backed `scop`, initializes vector storage, and leaves schedule/context fields null. `new_gimple_poly_bb` captures one basic block's raw Graphite metadata: data refs, scalar reads/writes, and condition vectors. `new_poly_bb` wraps that black-box form with polyhedral fields such as `domain`, `iterators`, and `drs`.

`new_poly_dr` allocates a data reference object, assigns a unique numeric ID, links it into the owning `poly_bb`, and prints access/subscript information when dumps are enabled. `free_scop` walks the whole ownership tree in reverse, freeing gimple poly BB payloads, SESE info, poly BBs, ISL objects, vectors, and schedules.

The rest of the file is observability infrastructure. High-level printers render SCoP structure, conditions, cases, bodies, parameters, and data refs. Low-level printers use ISL's printer APIs, mostly in YAML block form, to serialize sets, maps, schedules, and ASTs. These are heavily used by other Graphite stages when `dump_file` is active.

## Dependencies
- GCC allocation and vector utilities (`XNEW`, `XDELETE`, `vec<>`).
- GIMPLE/CFG dump helpers (`print_gimple_stmt`, `dump_bb`, `print_generic_expr`).
- ISL memory/printer APIs for sets, maps, schedules, constraints, and ASTs.
- SESE helpers from `sese.h` and Graphite definitions from `graphite.h`.

## Integration Points
- All higher Graphite phases depend on these constructors and lifetime rules.
- `graphite-scop-detection.cc` creates `gimple_poly_bb` and `scop` objects here.
- `graphite-sese-to-poly.cc` populates polyhedral fields allocated here.
- `graphite-optimize-isl.cc` and `graphite-isl-ast-to-gimple.cc` depend on the schedule/context fields and dump helpers.
- `the_isl_ctx` is set in `graphite.cc` before these printers are used.

## Risks
- `the_isl_ctx` is global process state for printing, so misuse outside the active Graphite context would be hazardous.
- Ownership is spread across several nested object types; leaks or double-frees would likely appear when partial SCoP construction fails.
- `new_poly_dr` uses a static monotonically increasing ID, which is fine for debugging but not stable across compiler runs and not scoped per function/SCoP.
- `PDR_ACCESSES` is defined as `(NULL)` in the header, so any code expecting a macro accessor rather than direct field access would be misleading.

## Test/Build Signals
- Built only when `HAVE_isl` is enabled.
- This file has no standalone tests; its main validation surface is through dump output and through the success of all downstream Graphite phases that rely on correct object ownership.
- Extensive debug functions indicate inspection through compiler dumps is a primary support mechanism.
