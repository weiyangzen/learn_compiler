# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/printf.mli

## Purpose
This interface file declares typed formatted-output entry points and continuation variants. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Representative exports: `val fprintf : out_channel -> ('a, out_channel, unit) format -> 'a`; `val printf : ('a, out_channel, unit) format -> 'a`; `val eprintf : ('a, out_channel, unit) format -> 'a`; `val sprintf : ('a, unit, string) format -> 'a`; `val bprintf : Buffer.t -> ('a, Buffer.t, unit) format -> 'a`; `val ifprintf : 'b -> ('a, 'b, 'c, unit) format4 -> 'a`; `val kfprintf : (out_channel -> 'd) -> out_channel -> ('a, out_channel, unit, 'd) format4 -> 'a`; `val ikfprintf : ('b -> 'd) -> 'b -> ('a, 'b, 'c, 'd) format4 -> 'a`

## Control Flow
- Callers supply typed format descriptors; the runtime walks those descriptors to sequence writes, while the `k*` variants resume through user-provided continuations after formatting completes.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.06` under `stdcompat-current`
- typed format-string values
- continuation-aware format descriptors
- buffer accumulators
- OCaml output channels
- immutable string values

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.06`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Visible module references tie this interface to adjacent Stdlib/runtime modules: `Buffer`.

## Risks
- Typed formatting/scanning APIs are powerful but sensitive to mismatched format expectations, which tend to fail at runtime or through confusing type errors during integration.

## Test/Build Signals
- The file lives under `interfaces/4.06`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.06` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
