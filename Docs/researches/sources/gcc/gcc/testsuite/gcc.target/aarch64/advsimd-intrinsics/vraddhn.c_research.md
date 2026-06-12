# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vraddhn.c

## Purpose
Configures the shared narrowing-add template to test `vraddhn`, the rounded add-high narrow intrinsic family. The file itself is short because most execution logic is delegated to an include template.

## Important APIs/data structures
- `INSN_NAME` is set to `vraddhn` and `TEST_MSG` to `VRADDHN`, which parameterize the included `vXXXhn.inc` template.
- The local `expected` tables define the golden narrowed results for signed and unsigned 16->8, 32->16, and 64->32 operations.
- The file includes `<stdint.h>`/`<cstdint>` conditionally so the template can use fixed-width types in both C and C++ modes.

## Control flow
1. The file defines the expected vectors and template configuration macros.
2. `vXXXhn.inc` is included; by naming convention and macro usage, it supplies the actual `exec_*` function, input setup, intrinsic invocation, checks, and `main`.
3. All control flow visible from this file is therefore declarative rather than explicit.

## Dependencies
- `<arm_neon.h>`, `arm-neon-ref.h`, and `compute-ref-data.h`.
- `vXXXhn.inc` provides the reusable implementation logic for high-narrow arithmetic tests.

## Integration points
- Integrates with a shared template used by multiple `*addhn*` and similar tests, reducing duplication while keeping file-local expected data.
- The explicit expected arrays make this file the authoritative contract for `vraddhn` results even though the execution logic lives elsewhere.

## Risks
- Since execution is include-driven, debugging requires reading the template in addition to this file.
- The file only reveals the configured expectations, not the exact setup path, so misunderstandings about the test flow are easy if the include is not consulted.
- Changes to `vXXXhn.inc` can alter behavior across several tests simultaneously.

## Test/build signals
- No local `dg-*` directives are present.
- The key signal is whether the template-driven execution produces the exact narrowed results declared in this file’s `expected` arrays.
