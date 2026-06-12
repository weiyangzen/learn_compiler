# Research: sources/gcc/gcc/m2/gm2-compiler/M2DriverOptions.def

## Purpose
This module defines the interface for scanning gm2 driver options that must be forwarded into CPP argument handling.

## Important APIs/Data Structures
The only exported procedure is `ScanCppArgs(i: CARDINAL) : CARDINAL`. Although `DynamicStrings.String` is imported, no string type is exposed in the signature, implying the implementation likely mutates hidden command-line state while returning the next argument index to inspect.

## Control Flow
The expected flow is iterative argument scanning: a caller passes the current index, `ScanCppArgs` consumes however many preprocessing-related arguments it recognizes, updates internal state for the eventual CPP command line, and returns the next index.

## Dependencies
It imports `DynamicStrings.String`, suggesting hidden interaction with dynamic command-line assembly.

## Integration Points
This module bridges gm2 driver argument parsing and the lower preprocessing pipeline. It likely cooperates with defaults from `M2Defaults` and source-opening logic that depends on the resulting CPP configuration.

## Risks
Index-based scanning APIs are prone to off-by-one and option-arity mistakes. Because command-line accumulation is hidden, failures may only appear later when preprocessing uses an incomplete or malformed command line.

## Test/Build Signals
Important signals are correct advancement over single-argument and multi-argument CPP options and stable reconstruction of the intended preprocessing command. Build-level issues are low risk; behavioral issues would surface in driver option tests.
