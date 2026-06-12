# Research: sources/gcc/gcc/config/sparc/sparc-opts.h

## Purpose
This header defines SPARC option enums shared by the backend for processor selection, code model, and memory model handling.

## Important APIs/Data Structures
- `enum sparc_processor_type`, including classic SPARC, LEON, UltraSPARC, Niagara, M8, and `PROCESSOR_NATIVE`.
- `enum sparc_code_model_type` with `CM_32`, `CM_MEDLOW`, `CM_MEDMID`, `CM_MEDANY`, and `CM_EMBMEDANY`.
- `enum sparc_memory_model_type` with `SMM_DEFAULT`, `SMM_RMO`, `SMM_PSO`, `SMM_TSO`, and `SMM_SC`.

## Control Flow
The file contains only declarations. The enums are consumed later by option parsing, machine descriptions, and emission logic that branch on processor or memory-model choice.

## Dependencies
It relies on SPARC machine-description and option-override code using enum values consistently, as noted in the comments about matching MD `cpu` attributes and option tables.

## Integration Points
Any backend code that interprets `-mcpu=`, code-model options, or memory-ordering options uses these enums. `sparc-protos.h` and SPARC implementation files refer to them indirectly.

## Risks
Enum value ordering matters because comments state it must match machine-description attributes and option tables. Reordering or inserting values carelessly can desynchronize user options from generated code.

## Test/Build Signals
Option parsing tests, `-mcpu` codegen tests, and membar/memory-model regression tests are the main validation points. Build errors can also appear if MD attributes and these enums drift apart.
