# Research: sources/cmake/Source/cmCommandLineArgument.h

## Purpose
Defines a reusable template for parsing one command-line option shape and dispatching the parsed value into user-provided storage callbacks. It is a small command-line parser building block used elsewhere in CMake.

## Important APIs/Data Structures
- `template <typename FunctionSignature> struct cmCommandLineArgument`.
- Parsing enums: `Values` (`Zero`, `One`, `Two`, `ZeroOrOne`, `OneOrMore`), `RequiresSeparator`, and `ParseMode`.
- Stored metadata: `InvalidSyntaxMessage`, `InvalidValueMessage`, `Name`, `Type`, `SeparatorNeeded`, `StoreCall`.
- Main methods: `matches`, `parse`, `setToTrue`, `setToValue`.
- Internal helpers: `extract_single_value`, `IsFlag`, and `ArgumentLambdaHelper`.

## Control Flow
- `matches` performs fast shape detection based on whether the option takes values and whether separators are mandatory. It supports exact matches, `--opt=value`, and `--opt value` forms depending on configuration.
- `parse` branches on `Values` and handles each cardinality explicitly:
  - `Zero` requires exact syntax and calls the store callback with an empty string.
  - `One` and `ZeroOrOne` either consume the next positional token or parse an inline value; `ZeroOrOne` can legally fall back to an empty string.
  - `Two` requires two following non-flag tokens and concatenates them with `;`.
  - `OneOrMore` accumulates consecutive non-flag tokens into a `;`-separated list.
- Parse failures are classified into syntax errors, missing/invalid value errors, or callback-level invalid results, with diagnostics emitted through `cmSystemTools::Error`.
- `ArgumentLambdaHelper` generates standard callbacks that set booleans or string-like variables without hand-writing lambdas at each call site.

## Dependencies
- `cm::optional`, `cm::string_view`, `cmsys/String.h`.
- `cmStringAlgorithms` and `cmSystemTools` for prefix checks and error emission.
- Standard `std::function` and container/string support.

## Integration Points
- Intended as a composable option-spec primitive for command-line tools inside the CMake ecosystem.
- The callback-based design lets parser clients map validated option values directly into their own state without a separate decode phase.
- Semicolon-joined multi-value output aligns with CMake list conventions.

## Risks
- `IsFlag` treats any token beginning with `-` as a flag unless the next character is a digit, which is pragmatic but can misclassify edge-case values.
- `Two` and `OneOrMore` encode multiple values as a single semicolon-delimited string, so callers must remember to re-split according to CMake list semantics.
- Diagnostics are emitted as side effects during parsing rather than being returned structurally.

## Test/Build Signals
- Strong regression coverage should include inline vs separated values, zero-or-one omission, negative numeric values, repeated non-flag accumulation, and invalid separator syntax.
- Header-only behavior means most breakage will appear in downstream parser tests rather than standalone build failures.
