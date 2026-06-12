# Research: sources/gcc/gcc/m2/pge-boot/GFormatStrings.h

## Purpose
`GFormatStrings.h` declares a pseudo-`printf` formatting interface for GNU Modula-2 dynamic strings. In the provided subset it is contract-only: the header shows the formatting API shape and its dependence on `DynamicStrings_String`, but there is no implementation file in the listed sources.

## Important APIs/Data Structures
- The header exports no new structs; it reuses `DynamicStrings_String` from `GDynamicStrings.h`.
- `FormatStrings_Sprintf0` returns a formatted `DynamicStrings_String` from `fmt` alone, mainly translating escapes.
- `FormatStrings_Sprintf1` through `FormatStrings_Sprintf4` progressively support one to four encapsulated arguments, with comments indicating `%s` and `%d` style replacement.
- `FormatStrings_HandleEscape` explicitly exposes escape-sequence processing, including named escapes and numeric `\x[hex]` / `\[octal]` forms according to the header comment.

## Control Flow
- Interface-level formatting flow is: build or receive a `DynamicStrings_String` format -> call the matching `SprintfN` helper for the available argument count -> receive a new `DynamicStrings_String`.
- `HandleEscape` can also be used directly when callers want escape translation without value substitution.
- Because no implementation is present in this subset, placeholder-scanning order, ownership of result strings, and error behavior are only partially inferable from the API comments.

## Dependencies
- The header depends on `GSYSTEM.h` and `GDynamicStrings.h`.
- All returned values and the main format parameter use `DynamicStrings_String`, making this API directly dependent on the dynamic-string runtime.
- `extern "C"` and `_FormatStrings_C` / `EXTERN` follow the same generated ABI pattern as the rest of the directory.

## Integration Points
- `GDynamicStrings.h` is the critical integration surface: every formatter consumes and returns that opaque string handle.
- In this subset there is no `GFormatStrings.cc`, so consumers compile against the declarations here and rely on an implementation elsewhere in the broader runtime.
- The API complements the ad hoc error-formatting logic seen in `GFIO.cc`; both address formatting, but this header is the dedicated dynamic-string-facing contract.

## Risks
- The API counts arguments by separate entry points rather than variadics, so callers must choose the correct function manually.
- Arguments are typed as `const unsigned char *` plus high bounds, which preserves generator conventions but makes misuse easier than richer typed formatting wrappers.
- The comment promises broader escape handling than the `GFIO.cc` helper implements for error messages, so consumers should not assume identical semantics across formatting code paths.
- Result ownership is not described in the header; callers likely need to follow the `DynamicStrings` lifecycle rules explicitly.

## Test/Build Signals
- The file is generated from `FormatStrings.def`, so ABI shape is generator-controlled.
- Inclusion of `GDynamicStrings.h` is a build signal that any formatter implementation must link against the dynamic-string runtime.
- Since only declarations are present here, test/build confirmation in this subset depends on presence of the implementation in another compilation unit outside the listed files.
