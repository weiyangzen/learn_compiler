# Research: sources/gcc/gcc/m2/gm2-libs/M2EXCEPTION.def

## Purpose

The definition module exposes the public interface for `M2EXCEPTION`, defining the types and procedures other gm2-libs components are expected to import.

## Important APIs/Data Structures

- `M2Exceptions =`
- `(indexException,     rangeException,         caseSelectException,  invalidLocation,`
- `functionException,  wholeValueException,    wholeDivException,    realValueException,`
- `M2Exception`: `PROCEDURE M2Exception () : M2Exceptions;`
- `IsM2Exception`: `PROCEDURE IsM2Exception () : BOOLEAN;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `M2Exception`, `IsM2Exception`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- No `FROM ... IMPORT ...` dependencies are declared in the definition module.

## Integration Points

- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- This module gives callers a read-only view of exception state, which makes it a lightweight inspection layer beside the active runtime exception machinery.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.

## Test/Build Signals

The `.def` file itself has no direct test harness or build recipe metadata; validation has to come from module consumers and compiler/runtime integration tests.
