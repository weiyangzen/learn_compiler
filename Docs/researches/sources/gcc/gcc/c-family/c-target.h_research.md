# Research: sources/gcc/gcc/c-family/c-target.h

## Purpose
This header materializes the C-family target hook table type. It turns the abstract hook list in `c-target.def` into a concrete `struct gcc_targetcm` with one function-pointer field per hook.

## Important APIs/Data Structures
- Macro remapping:
  - `DEFHOOKPOD(NAME, DOC, TYPE, INIT) TYPE NAME;`
  - `DEFHOOK(NAME, DOC, TYPE, PARAMS, INIT) TYPE (* NAME) PARAMS;`
  - `HOOKSTRUCT(FRAGMENT) FRAGMENT`
- `#include "c-target.def"`: expands the hook list into fields.
- `extern struct gcc_targetcm targetcm;`: the global hook table instance provided by the target.

## Control Flow
- No runtime control flow exists here.
- The file’s behavior is declarative: redefine the hook DSL macros, include `c-target.def`, and emit the structure fields.

## Dependencies
- `sources/gcc/gcc/c-family/c-target.def`
- Whatever code later defines the global `targetcm` instance

## Integration Points
- Consumed by C-family front-end code that references `targetcm.<hook>`.
- The global `targetcm` instance is the handoff point between generic front-end logic and target-specific behavior.
- Must stay in sync with the hook declarations in `c-target.def`.

## Risks
- Struct layout is generated rather than explicit, so accidental hook-signature changes propagate widely.
- If `targetcm` is not defined by a target or initialized inconsistently, failures will show up at link time or as null callback use at runtime.

## Test/Build Signals
- Build signal is successful compilation of all users of `targetcm`.
- Link signal is successful resolution of `targetcm`.
- Runtime coverage comes indirectly from front-end tests that exercise target callbacks such as option handling or implicit preincludes.
