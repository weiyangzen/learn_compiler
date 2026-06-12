# Research: sources/coccinelle/parsing_c/unparse_c.mli

## Purpose
`unparse_c.mli` defines the public surface of the C unparser. It exposes how callers request serialization of parsed/transformed C to an output file while optionally selecting between full token-aware unparsing and direct string emission.

## Important APIs/Data Structures
- `type ppmethod = PPnormal | PPviastr`
  Selects the output strategy per toplevel item.
  - `PPnormal` means run the full unparse pipeline.
  - `PPviastr` means use the stored string payload directly.
- `pp_program : (Parse_c.toplevel2 * ppmethod) list -> Common.filename -> unit`
  Main entry point for mixed-mode output of multiple toplevel fragments.
- `pp_program_default : Parse_c.program2 -> Common.filename -> unit`
  Convenience wrapper that treats every toplevel as `PPnormal`.

## Control Flow
- The interface itself contains no executable control flow, but it enforces a two-entry-point design:
  - advanced callers can choose `ppmethod` item by item;
  - simpler callers use `pp_program_default` and rely on the implementation to map the whole program to `PPnormal`.
- By exposing only file-output functions, the module commits callers to batch-oriented emission rather than incremental/string-return APIs.

## Dependencies
- `Parse_c.toplevel2` and `Parse_c.program2` define the parsed program/toplevel payloads accepted by the unparser.
- `Common.filename` fixes the output target representation used across the codebase.

## Integration Points
- Any transformation pipeline that produces `Parse_c` toplevels can call into this module to materialize output.
- The exposed `ppmethod` leaks a performance/behavior choice from the implementation: callers that already have trusted source strings can bypass full token reconstruction on selected items.
- The interface is also the contract consumed by modules that do not need to know about the internal token phases in `unparse_c.ml`.

## Risks
- The interface is intentionally narrow, so callers cannot directly influence lower-level formatting controls beyond choosing `PPnormal` vs `PPviastr`.
- `PPviastr` exposes a trust boundary: callers must ensure the stored string is valid and corresponds to the intended transformed content, because it bypasses repair/normalization logic in the implementation.
- The lack of string-returning APIs means testing and composition are likely forced through filesystem writes or custom wrappers.

## Test/Build Signals
- Build signal is simple and strong: any signature drift between `.mli` and `.ml` is caught by the OCaml compiler.
- Functional validation should cover both exported paths:
  - `pp_program_default` on ordinary transformed programs,
  - `pp_program` with mixed `PPnormal`/`PPviastr` inputs.
