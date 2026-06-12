# Research: sources/gcc/gcc/m2/gm2-compiler/M2CaseList.def

## Purpose
This module models ISO Modula-2 case-label lists and variant-record case metadata, including overlap, coverage, and type checks.

## Important APIs/Data Structures
No concrete data type is exported, but the API clearly manages internal case entities and label lists. `PushCase`/`PopCase` manage a case stack, `ElseCase` marks presence of an else branch, `BeginCaseList`/`EndCaseList` delimit label collection, `AddRange` adds a range, and the query/check procedures validate resolution, type compatibility, overlap, and missing bounds. `WriteCase` provides a textual rendering hook.

## Control Flow
Callers start a case context with `PushCase`, create one or more label lists, add ranges, close the list, run validation queries, and finally pop the case context. The API supports both statement cases and variant-record cases, with `rec`, `va`, and `expr` selecting the scenario.

## Dependencies
It imports `DynamicStrings.String` and `Lists.List`, implying internal use of string formatting and list-based storage of case labels or bounds.

## Integration Points
This module sits in semantic analysis around `CASE` statements and variant records. Its validation routines are likely invoked after constant evaluation and type declaration have progressed far enough to know case bounds.

## Risks
The interface depends on strict sequencing; calling validation before all ranges are added or before constants are resolvable could produce misleading results. Coverage and overlap checks are also classic sources of off-by-one and subrange bugs.

## Test/Build Signals
Strong signals are correct detection of unresolved bounds, overlapping ranges, and uncovered variant cases, plus correct handling of else clauses. Build-level problems would likely appear when parser or semantic code references these routines during case processing.
