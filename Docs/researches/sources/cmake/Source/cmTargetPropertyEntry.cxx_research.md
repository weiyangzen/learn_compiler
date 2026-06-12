# Research: sources/cmake/Source/cmTargetPropertyEntry.cxx

## Purpose
Implements the runtime wrapper used for target property entries that may be plain strings or compiled generator expressions.

## Important APIs/Data Structures
Two concrete subclasses exist: `TargetPropertyEntryString`, which returns a stored `BT<std::string>` unchanged, and `TargetPropertyEntryGenex`, which owns a `cmCompiledGeneratorExpression`. `TargetPropertyEntry::Create` chooses between them by scanning for generator-expression syntax and optionally marking the compiled expression for buildsystem evaluation.

## Control Flow
Creation checks `cmGeneratorExpression::Find`. Plain strings become cheap immutable wrappers. Generator-expression strings are parsed immediately into compiled form, and later `Evaluate` runs them against a `cm::GenEx::Context`, head target, and optional DAG checker. Backtrace and original input retrieval are delegated to the concrete entry type.

## Dependencies
Depends on `cmGeneratorExpression`, `cmCompiledGeneratorExpression`, `cmLinkItem`, `cmListFileCache`, and `cmake`.

## Integration Points
This abstraction is used by generator-side property evaluation code to defer expression expansion until the correct target/configuration context is known while still keeping source backtraces.

## Risks
Generator expressions introduce context-sensitive and DAG-sensitive evaluation. If plain strings are misclassified or buildsystem-evaluation flags are wrong, downstream link/interface resolution can diverge from configure-time expectations.

## Test/Build Signals
Tests should cover plain-string passthrough, genex parsing, backtrace retention, and `GetHadContextSensitiveCondition`. Build success depends on consistent interfaces with the generator-expression subsystem.
