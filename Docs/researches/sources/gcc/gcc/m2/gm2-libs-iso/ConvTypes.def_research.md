# Research: sources/gcc/gcc/m2/gm2-libs-iso/ConvTypes.def

## Purpose
Defines shared result and scanner procedure types used by numeric conversion modules.

## Important APIs/Data Structures
- Types/constants: ConvResults = (* Values of this type are used to express the format of a string *) ( strAllRight, (* the string format is correct for the corresponding conversion *) strOutOfRange, (* the string is well-formed but the value cannot be represented *) strWrongFormat, (* the string is in the wrong format for the conversion *) strEmpty (* the given string is empty *) );, ScanClass = (* Values of this type are used to classify input to finite state scanners *) ( padding, (* a leading or padding character at this point in the scan - ignore it *) valid, (* a valid character at this point in the scan - accept it *) invalid, (* an invalid character at this point in the scan - reject it *) terminator (* a terminating character at this point in the scan (not part of token) *) );, ScanState = (* The type of lexical scanning control procedures *) PROCEDURE (CHAR, VAR ScanClass, VAR ScanState);

## Control Flow
This file is interface-only: it declares exported types, constants, and procedures but contains no executable implementation. Control flow therefore lives in the matching implementation module or compiler builtins, while this file fixes the source-level contract that importing Modula-2 code depends on.

## Dependencies
The module is largely self-contained at the declaration level and relies mainly on its eventual implementation module and compiler builtins.

## Integration Points
The module lives in `gm2-libs-iso`, so it participates in the ISO-library surface exposed to user Modula-2 programs and depends on consistent matching implementations elsewhere in the runtime.

## Risks
Because this file is an interface contract, the main risk is declaration drift: parameter lists, enum ordering, or exception semantics can diverge from the backing implementation without being obvious at the call site.

## Test/Build Signals
There is no executable body here, so the main signals are successful compilation/import resolution by `gm2` and successful linkage against an implementation module that matches the exported signatures. Any regression will usually surface as interface mismatch, missing symbols, or behavior differences in higher-level library tests.
