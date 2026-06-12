# Research: sources/coccinelle/parsing_c/flag_parsing_c.mli
## Purpose
Publishes the mutable global configuration surface for the parsing subsystem.

## Important APIs/data structures
- Exposes path/macro refs, verbosity/debug refs, feature toggles, cache controls, integer-threshold controls, formatting controls, and helper functions like `add`, `set_int_bits`, `set_long_bits`, `set_linux_spacing`, and `set_smpl_spacing`.
- Exposes the `spacing` enum with `LINUX` and `SMPL`.

## Control flow
- Interface only; the notable contract is shared mutable state accessed throughout the parser stack.

## Dependencies
- No complex type dependencies beyond primitive refs and the `spacing` variant.
- Implicitly coupled to every consumer that reads these globals.

## Integration points
- Any parser, CFG, unparser, or comparison code can alter or observe these settings.
- The API is effectively the subsystem’s runtime configuration bus.

## Risks
- Very broad global surface increases hidden coupling.
- The interface does not distinguish user-facing configuration from internal debugging toggles, so misuse is easy.

## Test/build signals
- Compile-time compatibility is simple but wide-reaching.
- Behavioral coverage depends on tests or corpus runs across multiple flag combinations.
