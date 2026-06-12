# Research: sources/gcc/gcc/diagnostics/macro-unwinding.cc

## Purpose
`macro-unwinding.cc` emits explanatory notes for diagnostics that originate from tokens produced by macro expansion. Its goal is to reconstruct and print the expansion chain so users can see both where a problematic token appears in a macro definition and where the enclosing macros were expanded.

## Important APIs/Data Structures
- `loc_map_pair` stores a `line_map_macro*` plus the corresponding `location_t` while unwinding nested expansions.
- `maybe_unwind_expanded_macro_loc` is the core implementation that walks libcpp line maps and appends diagnostic notes.
- `virt_loc_aware_text_finalizer` is the finalizer hook used by front ends to run macro unwinding after emitting the main text diagnostic.

## Control Flow
`maybe_unwind_expanded_macro_loc` first checks whether the given location belongs to a macro expansion. If not, it returns immediately. Otherwise it repeatedly records the current macro map and location, then calls `linemap_unwind_toward_expansion` until it reaches an ordinary source map. It then iterates over the collected expansion frames, resolves definition and expansion locations, filters out reserved/system-header cases, and emits either `in definition of macro` or `in expansion of macro` notes through `text_sink::append_note`. The first frame gets special handling to avoid redundant definition context when the primary diagnostic already points into that macro definition.

## Dependencies
- GCC line-map and location machinery from `tree.h`, `system.h`, and related headers.
- `diagnostics/text-sink.h` for note emission.
- `intl.h` for translatable strings.

## Integration Points
The main integration point is the text diagnostics finalization path: front ends that use libcpp can call `virt_loc_aware_text_finalizer` so macro-expansion notes are appended after the primary message/locus. Path output also calls `maybe_unwind_expanded_macro_loc` when an event range is tied to a macro-based location.

## Risks
- The logic relies on subtle line-map semantics, especially distinguishing definition, spelling, and expansion locations.
- Filtering system headers and reserved locations avoids noise, but can also hide expansion context if callers expect exhaustive traces.
- It is text-sink specific; alternate sinks need separate handling if they want equivalent macro traces.

## Test/Build Signals
There are no file-local selftests here. Correctness is signaled indirectly by macro-heavy diagnostics and by path-output behavior when events occur in macro expansions.
