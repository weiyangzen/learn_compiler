# Research: sources/gcc/gcc/testsuite/gcc.dg/darwin-aligned-globals.c

## Purpose
This file is a GCC `gcc.dg` testcase for Darwin target options, linker/assembler integration, section layout, and Apple-specific code-generation contracts. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `All non common vars are allowed larger alignment on modern systems.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: compile { target *-*-darwin*, dg-additional-options: -fcommon, dg-error: {requested alignment .[0-9]+. exceeds object file maximum.

## Important APIs/Data Structures
- Preprocessor helpers or probe macros: align_OK, align_BAD.
- GCC-specific attributes exercised directly: aligned (align_OK, aligned (align_BAD.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 1 `if`, 1 `for`. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile { target *-*-darwin*, dg-additional-options: -fcommon, dg-error: {requested alignment .[0-9]+. exceeds object file maximum.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. Darwin-specific option or linker behavior is part of the integration point, so the test depends on target specs, driver argument canonicalization, and assembler/linker cooperation. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/darwin-aligned-globals.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Attribute-sensitive cases can change behavior when front-end metadata propagation or target hooks are adjusted. Diagnostic tests are wording- and phase-sensitive; valid compiler improvements can still require testcase updates if the message text or emission location changes. Darwin target tests are especially configuration-sensitive because option rewriting, minimum-version encoding, and section semantics depend on target triples and external tool behavior.

## Test/Build Signals
Build/test signal summary: 24 source lines, 1112 bytes, 3 directive categories, harness mode `compile`. Expected diagnostics are embedded inline, so the compiler log is a first-class success signal.
