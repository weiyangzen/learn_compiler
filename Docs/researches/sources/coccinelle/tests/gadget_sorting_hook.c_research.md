# Research: sources/coccinelle/tests/gadget_sorting_hook.c

## Purpose
- This multi-case regression fixture exercises domain-specific gadget examples inside the Coccinelle `tests/` suite.
- The file is primarily an input specimen for parser, matcher, and rewrite validation rather than a standalone program.

## Important APIs/Data Structures
- Defines callable symbols such as `any_sort_func, main, rearrange_particle_sequence, soa_gather__particle_data_soa_t, soa_gather__sph_particle_data_soa_t, soa_invalidate_aos__particle_data, soa_invalidate_aos__sph_particle_data, soa_invalidate_soa__particle_data_soa_t, soa_invalidate_soa__sph_particle_data_soa_t, soa_scatter__particle_data_soa_t` that give the semantic patch engine concrete syntax to match.
- Introduces aggregate/type names `s` for type-aware matching and pretty-print validation.

## Control Flow
- Parsing starts from top-level declarations and function bodies, with `any_sort_func` and peers acting as anchors for match discovery.
- The body includes explicit returns, so the matcher and pretty-printer have to preserve or reason about those control edges.

## Dependencies
- Direct source dependencies are the included headers `stdlib.h`.
- At execution time this fixture depends on the Coccinelle test harness in `sources/coccinelle/testing.ml` / `testing.mli`, which pair test inputs with semantic patches and expected outputs by basename convention.

## Integration Points
- The filename integrates with the test runner through basename conventions: `testing.ml:testone` maps `foo.c` or `foo.cc` to `foo.cocci`, optional versioned variants, expected `.res`, and optional `.stdout` artifacts.
- The file contributes coverage for parser or rewrite regressions that would surface when `spatch --test`, `--ctestall`, or `--cpptestall` traverses the `tests/` tree.

## Risks
- The main risk is semantic drift between the fixture and its sibling semantic patch/expected-output files, because the source snippet itself encodes only half of the regression contract.

## Test/Build Signals
- File extension `.c` marks this as a C test asset.
- Line count is 27, which fits the pattern of a targeted regression specimen rather than production code.
- Includes present: `stdlib.h`.
