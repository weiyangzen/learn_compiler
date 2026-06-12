# Research: sources/gcc/gcc/config/c6x/gensched.sh

## Purpose
This script generates `c6x-sched.md` from `c6x-sched.md.in`. It expands one abstract scheduling template into concrete machine-description fragments for both register-file sides and for cross-path versus same-side issue cases.

## Important APIs/Data Structures
Its interface is `gensched.sh <template>`, writing generated text to stdout. The important data model is encoded in the nested loops over `cross in {n,y}` and `side in {1,2}`. Placeholders such as `_CROSS_`, `_CUNIT_`, `_N_`, `_RF_`, and `_NX_` are replaced by `sed` according to the current variant.

## Control Flow
The script emits a generated-file banner, then iterates over four variants: side 1/2 crossed with cross-path enabled or disabled. For each variant it computes the register-file letter, opposite-side number, and optional cross unit suffix, prints a short comment block, and runs `sed` over the input template with the chosen substitutions.

## Dependencies
It depends on the placeholder vocabulary embedded in `c6x-sched.md.in`. The generated scheduling attributes are consumed by GCC’s automaton generator and by `c6x.cc`, which queries attributes such as issue cycles, reservation cycles, predicability, and instruction types through `get_attr_*`.

## Integration Points
`config/c6x/t-c6x` rebuilds `c6x-sched.md` and lists it in `MD_INCLUDES`, so the generated file becomes part of recognizer, attribute, and scheduler-table generation. The custom scheduler in `c6x.cc` relies directly on the semantics of these generated scheduling descriptions.

## Risks
The script is structurally simple but semantically central. Placeholder drift or incorrect side/cross substitutions would corrupt scheduler automata and packetization assumptions. As with the other scripts, there is no defensive shell behavior, so malformed inputs can propagate into harder-to-debug machine-description failures.

## Test/Build Signals
The generation rule is explicit in `t-c6x`, and any normal `tic6x` backend build that refreshes generated files exercises this script. Failures typically show up during attribute-table generation, automaton generation, or target scheduling regressions rather than at script runtime.
