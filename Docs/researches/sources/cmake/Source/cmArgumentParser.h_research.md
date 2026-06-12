# Research: sources/cmake/Source/cmArgumentParser.h

## Purpose
Declares the full template front-end for CMake's reusable argument parser, including binding APIs, parser state, parse results, and the typed `cmArgumentParser<Result>` wrapper. Commands use this file to define keyword grammars declaratively.

## Important APIs/Data Structures
- Exposes or references `cmArgumentParser`.
- Exposes or references `cmExecutionStatus`.
- Exposes or references `cmMakefile`.
- Exposes or references `ArgumentParser`.
- Exposes or references `ParseResult`.
- Exposes or references `Continue`.

## Control Flow
Most control flow is template-expanded and caller-directed: command code builds bindings, parser state tracks keyword/value expectations, and parse execution is delegated into `ArgumentParser::Instance` methods implemented in the companion source file. The header itself mainly wires type relationships and overload sets.

## Dependencies
- Includes `cmConfigure.h`.
- Includes `cassert`.
- Includes `cstddef`.
- Includes `functional`.
- Includes `map`.
- Includes `set`.
- Includes `string`.
- Includes `utility`.

## Integration Points
Integrated as shared parsing infrastructure. Many command implementations bind keywords and positional arguments against these types and then use the produced parse result to drive validation. The listed companion file `sources/cmake/Source/cmArgumentParser.cxx` is the closest local implementation/declaration partner.

## Risks
Template changes here can break many commands at compile time or subtly alter overload selection at runtime. The parser's ergonomics rely on correct bindings between wrapper types, optional values, and keyword handlers.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmArgumentParser.h` with about 618 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code. Header-only surface with about 618 lines; it contributes via compilation rather than standalone execution. Includes `cmConfigure.h` to inherit the project's configuration macros. The presence of companion `sources/cmake/Source/cmArgumentParser.cxx` is the main build signal that this declaration is exercised.
