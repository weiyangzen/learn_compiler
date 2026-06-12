# Research: sources/coccinelle/parsing_c/test_parsing_c.mli

## Purpose
`test_parsing_c.mli` exposes the small public surface of the parser test harness needed by external callers.

## Important APIs/data structures
- `get_files : string -> string list`: file discovery helper for parser test batches.
- `test_compare_c : filename -> filename -> unit`: compare two C files and signal the result through Unix exit behavior.
- `actions : unit -> Common.cmdline_actions`: command-line action registry for the test harness.

## Control flow
- The interface contains no runtime logic.
- It deliberately exports only a narrow subset of the much larger implementation, keeping most test helpers internal to the module.

## Dependencies
- `Common.BasicType.filename`
- `Common.cmdline_actions`

## Integration points
- Lets higher-level CLI drivers import parser-testing actions without exposing every local debug helper.
- Couples directly to `test_parsing_c.ml`, where the actual command implementations live.

## Risks
- External users only see the high-level action registry and compare helper, so they depend on internal action names remaining stable.
- The interface does not document side effects such as Unix exit exceptions or global flag mutation.

## Test/build signals
- Signature checking between the `.mli` and `.ml` is the main direct signal.
- Runtime signal comes from invoking the exported `actions` or `test_compare_c`.
