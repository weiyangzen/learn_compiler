# Research: sources/cmake/Source/cmTargetCompileOptionsCommand.cxx

## Purpose
Implements `target_compile_options(...)`, including support for `BEFORE` ordering with backward-compatibility policy handling.

## Important APIs/Data Structures
Defines `TargetCompileOptionsImpl` over `cmTargetPropCommandBase`. Direct content is stored with `cmTarget::InsertCompileOption`. It consults policy `CMP0101` to decide whether `BEFORE` should be honored.

## Control Flow
The command delegates parsing to the base with `PROCESS_BEFORE` enabled. In direct-content handling, the code checks `CMP0101`; under `OLD` or `WARN` it disables prepending to preserve historical behavior, otherwise it inserts a backtrace-tagged joined option list at the front when requested. Interface content is appended to `INTERFACE_COMPILE_OPTIONS` via the base class.

## Dependencies
Depends on `cmPolicies`, `cmTarget`, `cmListFileCache`, `cmList`, and the shared parser base.

## Integration Points
Mutates target compile-option entries that later inform generator command-line emission.

## Risks
Ordering is policy-sensitive, so behavior can differ across projects depending on policy mode. The command stores option groups as semicolon lists, which can interact with later list expansion or generator-expression evaluation.

## Test/Build Signals
Tests should verify `BEFORE` under `CMP0101` old/new modes, interface propagation, and missing-target failures.
