# Research: sources/gcc/gcc/diagnostics/color.h

## Purpose
Declares the small public API for diagnostics colorization policy and semantic span lookup.

## Important APIs/Data Structures
Defines `diagnostic_color_rule_t` with `NO`, `YES`, and `AUTO` modes. Declares `colorize_start(bool,const char *,size_t)`, the convenience overload taking a NUL-terminated name, `colorize_stop(bool)`, and `colorize_init(diagnostic_color_rule_t)`.

## Control Flow
Clients choose a color rule once, typically during diagnostics-context initialization. Output code then asks for a start escape by semantic name and pairs it with `colorize_stop`. The API is intentionally stateless from the caller perspective even though the implementation maintains a global dictionary.

## Dependencies
Minimal header-level dependency footprint; it relies on `strlen` for the inline helper and on the implementation in `color.cc`.

## Integration Points
Called from diagnostics context setup and from formatting code that wants semantic colors such as `locus`, `warning`, or diff-specific spans. This header is also used by `changes.cc`.

## Risks
The API assumes callers use only predefined semantic names or tolerate empty-string fallbacks. Since the implementation is global, callers cannot maintain separate per-context palettes through this interface alone.

## Test/Build Signals
No tests here directly; behavior is validated by `color.cc` selftests and by downstream output code that exercises the named spans.
