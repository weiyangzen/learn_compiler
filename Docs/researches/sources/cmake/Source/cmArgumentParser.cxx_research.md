# Research: sources/cmake/Source/cmArgumentParser.cxx

## Purpose
Implements the runtime core of CMake's generic argument parser. It manages keyword lookup, positional dispatch, value consumption, and parse-result reporting for many higher-level commands.

## Important APIs/Data Structures
- Exposes or references `ArgumentParser`.
- Exposes or references `KeywordActionMap::Emplace`.
- Exposes or references `KeywordActionMap::Find`.
- Exposes or references `PositionActionMap::Emplace`.
- Exposes or references `PositionActionMap::Find`.
- Exposes or references `Instance::Bind`.

## Control Flow
The parser stores keyword and position actions in sorted vectors, then `Instance::Consume` walks one argument at a time, first checking for a keyword match, then positional bindings, then trailing-argument handlers, and finally the active keyword-value consumer. `FinishKeyword` validates minimum-value counts and records errors, while `ParseResult` converts collected keyword errors into either emitted diagnostics or `cmExecutionStatus` failures.

## Dependencies
- Includes `cmArgumentParser.h`.
- Includes `algorithm`.
- Includes `cmArgumentParserTypes.h`.
- Includes `cmExecutionStatus.h`.
- Includes `cmMakefile.h`.
- Includes `cmMessageType.h`.
- Includes `cmStringAlgorithms.h`.

## Integration Points
Integrated as shared parsing infrastructure. Many command implementations bind keywords and positional arguments against these types and then use the produced parse result to drive validation. The listed companion file `sources/cmake/Source/cmArgumentParser.h` is the closest local implementation/declaration partner.

## Risks
This file is shared infrastructure, so a change to binding semantics or keyword-finalization behavior can affect many commands at once. Error-reporting consistency and the exact Continue/ExpectAtLeast rules are the main compatibility boundaries.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmArgumentParser.cxx` with about 254 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
