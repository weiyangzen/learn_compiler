# Research: sources/gcc/gcc/common/config/fr30/fr30-common.cc

## Purpose
This file provides the FR30 backend's common target-hook instantiation with one unwind-policy override.

## Important APIs/Data Structures
Its important integration point is the macro override `TARGET_EXCEPT_UNWIND_INFO sjlj_except_unwind_info`, followed by the exported `targetm_common`.

## Control Flow
There is no local executable logic; the file selects the shared SJLJ unwind helper as FR30's exception-unwind policy.

## Dependencies
It depends on the common hook layer and the default `sjlj_except_unwind_info` implementation declared in `common-targhooks.h`.

## Integration Points
The FR30 backend inherits all other common defaults while forcing SJLJ exception handling through the hook table.

## Risks
The choice is simple but ABI-relevant. If FR30 ever gains a different unwind mechanism, this file is the common-hook point that must change.

## Test/Build Signals
The main signal is correct exception-model selection for FR30 builds.
