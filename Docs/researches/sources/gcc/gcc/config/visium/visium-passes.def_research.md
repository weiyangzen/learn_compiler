# Research: sources/gcc/gcc/config/visium/visium-passes.def

## Purpose
This pass-definition fragment injects the Visium-specific reorganization pass into GCC's pass pipeline.

## Important APIs/data structures
- `INSERT_PASS_AFTER (pass_delay_slots, 1, pass_visium_reorg)`

## Control flow
- GCC's pass-table generator reads this file and inserts `pass_visium_reorg` immediately after the first `pass_delay_slots` instance.
- The placement implies the Visium reorg pass expects delay-slot processing to have already run and wants to adjust RTL afterward rather than earlier in generic optimization.

## Dependencies
- Depends on GCC pass-pipeline generation infrastructure and the existence of `pass_delay_slots`.
- Requires the backend to provide `make_pass_visium_reorg`, declared in `visium-protos.h`.

## Integration points
- Connects the Visium backend's custom RTL pass into the global compiler pipeline.
- The effectiveness and correctness of `pass_visium_reorg` depend on this exact scheduling point.

## Risks
- Pass ordering is semantically important; moving the pass can invalidate assumptions about delay slots, hazard cleanup, or final branch layout.
- Since the file is declarative, errors may show up only as missing or misordered pass execution during compilation.

## Test/build signals
- Build failures should occur if the named pass or insertion point disappears.
- Validation should inspect the final pass pipeline and generated Visium assembly for transformations expected from the reorg pass.
