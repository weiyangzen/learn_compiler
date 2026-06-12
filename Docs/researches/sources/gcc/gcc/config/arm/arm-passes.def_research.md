# Research: sources/gcc/gcc/config/arm/arm-passes.def

## Purpose
This file injects ARM-specific optimization/lowering passes into GCC’s pass pipeline. In the current snapshot it contains a single scheduling rule that inserts the Branch Target Identification pass for ARM before branch shortening.

## Important APIs/Data Structures
- `INSERT_PASS_BEFORE (pass_shorten_branches, 1, pass_insert_bti);`
- The statement is a pass-manager macro invocation rather than a normal function definition.
- The referenced pass constructor is declared elsewhere as `make_pass_insert_bti(gcc::context *)` in `arm-protos.h`.

## Control Flow
- There is no local executable logic.
- The effective control flow is at pass-pipeline construction time:
  - when the pass definitions are expanded, GCC inserts `pass_insert_bti`
  - insertion happens before `pass_shorten_branches`
  - the priority/index argument `1` determines ordering among passes at that anchor point
- This ordering matters because BTI instrumentation needs to exist before later branch layout/shortening decisions finalize code shape.

## Dependencies
- Depends on GCC’s pass-definition macro environment supplying `INSERT_PASS_BEFORE` and the referenced pass IDs.
- Depends on ARM backend code providing the `pass_insert_bti` implementation and constructor.

## Integration Points
- Integrates the ARM backend with the global GCC pass manager.
- Couples directly to the BTI insertion pass and indirectly to any security or control-flow hardening features that require BTI markers.
- Connected to `arm-protos.h`, which advertises the constructor used by the pass infrastructure.

## Risks
- Pass order is the main risk. Moving this entry relative to `pass_shorten_branches` can change final code layout, hardening coverage, or legality of generated branch forms.
- Macro-based pass registration is terse; accidental deletion or typo here can silently remove the pass from the pipeline if not caught by tests.
- The file’s minimalism means each line is high-impact. There is no redundancy or fallback registration path in this file.

## Test/Build Signals
- Successful pass-manager compilation is the first build signal that the macro invocation and pass symbol still match GCC internals.
- Runtime or tests that inspect emitted BTI instructions are the behavioral signal that this pass registration is still effective.
- Because the file only adds one pass, any change to generated BTI behavior should immediately prompt checking this file and the corresponding pass implementation together.
