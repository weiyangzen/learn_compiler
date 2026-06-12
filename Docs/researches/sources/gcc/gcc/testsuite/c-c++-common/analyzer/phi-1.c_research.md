# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/phi-1.c

## Purpose
Focuses on PHI-node and merge-point reasoning, checking that value propagation through SSA joins does not lose the facts needed for later warnings.

## Important APIs and Data Structures
- Defined test entry points: `_nl_expand_alias`.
- Named data structures/types: `size_t`.

## Control Flow
The main flow in `_nl_expand_alias` includes a `while` loop that keeps states alive across repeated checks, splits state with conditional guards before the interesting operation. Most checks are anchored immediately next to the relevant statement via `dg-warning`, `dg-message`, or analyzer builtins so GCC's testsuite can compare path facts against exact source locations.

## Dependencies
- Includes: `../../gcc.dg/analyzer/analyzer-decls.h`.
- External interfaces under test: `foo`, `bar`.
- Relies on GCC's analyzer test declarations for helpers such as `__analyzer_eval`, `__analyzer_dump_exploded_nodes`, and related introspection hooks.

## Integration Points
- Integrates with DejaGnu through `dg-do`, so the file is validated by expected warnings, notes, bogus-diagnostic suppression, target gating, or extra compiler flags.

## Risks
- Risk is mostly around analyzer precision drift: if symbolic facts merge earlier or later than before, the expected warning text can change.

## Test/Build Signals
- Directives present: `dg-do`.
- The file is still a build/test signal even without warning text because its directives constrain options, targets, or parser behavior.
