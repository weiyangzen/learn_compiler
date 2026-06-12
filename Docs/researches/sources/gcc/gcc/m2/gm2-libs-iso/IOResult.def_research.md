# Research: sources/gcc/gcc/m2/gm2-libs-iso/IOResult.def

## Purpose
Declares a small compatibility layer that re-exports per-channel read results from `IOChan`.

## Important APIs/Data Structures
- Types/constants: ReadResults = IOConsts.ReadResults;, ReadResults = (* This type is used to classify the result of an input operation *) ( notKnown, (* no read result is set *) allRight, (* data is as expected or as required *) outOfRange, (* data cannot be represented *) wrongFormat, (* data not in expected format *) endOfLine, (* end of line seen before expected data *) endOfInput (* end of input seen before expected data *) );
- Exported procedures: ReadResult (cid: IOChan.ChanId): ReadResults
- Imported modules: IMPORT IOConsts, IOChan;

## Control Flow
This file is interface-only: it declares exported types, constants, and procedures but contains no executable implementation. Control flow therefore lives in the matching implementation module or compiler builtins, while this file fixes the source-level contract that importing Modula-2 code depends on.

## Dependencies
Direct module dependencies are declared through imports: IMPORT IOConsts, IOChan;.

## Integration Points
The module lives in `gm2-libs-iso`, so it participates in the ISO-library surface exposed to user Modula-2 programs and depends on consistent matching implementations elsewhere in the runtime.

## Risks
Because this file is an interface contract, the main risk is declaration drift: parameter lists, enum ordering, or exception semantics can diverge from the backing implementation without being obvious at the call site.

## Test/Build Signals
There is no executable body here, so the main signals are successful compilation/import resolution by `gm2` and successful linkage against an implementation module that matches the exported signatures. Any regression will usually surface as interface mismatch, missing symbols, or behavior differences in higher-level library tests.
