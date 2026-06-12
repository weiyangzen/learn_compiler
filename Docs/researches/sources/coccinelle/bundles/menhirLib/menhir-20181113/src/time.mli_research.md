# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/time.mli

## Purpose
This interface defines Menhir's small profiling API for phase ticks and reusable chronometers.

## Important APIs/Data Structures
- `tick : string -> unit`
- Abstract `type chrono`
- `fresh : unit -> chrono`
- `chrono : chrono -> (unit -> 'a) -> 'a`
- `display : chrono -> string -> unit`

## Control Flow
- Interface-only file. Comments describe two timing styles: global sequential ticks and independent chronometers.

## Dependencies
- No concrete runtime dependencies are exposed in the signature.

## Integration Points
- Consumers can instrument arbitrary computation without exposing how timings are stored or printed.

## Risks
- The abstract type hides implementation details, but the signature leaves the output destination and timing basis implicit.

## Test/Build Signals
- The presence of both coarse and fine timing APIs suggests this module supports real profiling workflows rather than ad hoc debugging.
