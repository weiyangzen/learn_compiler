# Research: sources/cmake/Source/cmConditionEvaluator.h

## Purpose
Declares the condition-evaluation service used to interpret CMake boolean expressions against a makefile context and backtrace.

## Important APIs And Data Structures
The public API is `IsTrue(std::vector<cmExpandedCommandArgument> const&, std::string&, MessageType&)`. Private helpers split the evaluator by concern: symbol lookup (`GetDefinitionIfUnquoted`, `GetVariableOrString`), lexical recognition (`IsKeyword`, `matchKeys`), scalar truth conversion (`GetBooleanValue`), and five precedence handlers (`HandleLevel0` through `HandleLevel4`). `cmArgumentList` is forward-declared here and implemented in the `.cxx` file as the mutable reduction list.

## Control Flow
The header exposes a precedence-driven design instead of a recursive-descent parser. Parentheses, predicates, binary operators, `NOT`, and `AND`/`OR` each get a dedicated pass. That is the main architectural signal from this file.

## Dependencies
It depends on `cmListFileCache` for backtrace storage, `cmPolicies` for cached policy state, `cmValue` for definition lookup, and `cmExpandedCommandArgument`/`cmMakefile` via forward declarations. `cmext/string_view` and `MessageType` support keyword checks and error reporting.

## Integration Points
The constructor binds the evaluator to one makefile and one backtrace, so callers can reuse a consistent semantic environment across multiple condition evaluations. The `MessageType&` output parameter ties the evaluator directly into CMake's diagnostic plumbing.

## Risks
The API returns a boolean for both successful false evaluations and some invalid-expression situations, relying on `errorString` and `status` for disambiguation. Callers must respect that contract. The private helper count also indicates that implementation drift between declaration and definition could be easy to introduce.

## Test/Build Signals
The narrow public surface makes unit-style testing straightforward: expression vectors in, boolean/error/status out. Compile-time checking also strongly enforces parity with the implementation because most helpers are declared here.
