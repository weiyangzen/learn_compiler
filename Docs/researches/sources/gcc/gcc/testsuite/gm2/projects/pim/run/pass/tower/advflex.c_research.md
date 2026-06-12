# Research: sources/gcc/gcc/testsuite/gm2/projects/pim/run/pass/tower/advflex.c

## Purpose
This file is a flex-generated C scanner used by the GNU Modula-2 tower test. It tokenizes adventure-map style input for the `advflex` Modula-2 interface and exposes token state through exported globals and wrapper entrypoints.

## Important APIs/Data Structures
- `toktype`, `advflex_currenttoken`, and `advflex_currentinteger` mirror the `.def` contract for the consumer.
- Flex runtime structures such as `YY_BUFFER_STATE`, `yy_buffer_state`, transition tables (`yy_accept`, `yy_nxt`, `yy_chk`), and buffer stack globals implement the scanner engine.
- Wrapper-facing functions include `advflex_OpenSource`, `advflex_CloseSource`, `advflex_GetToken`, plus the generated `yylex`, buffer helpers, and `yywrap` plumbing.
- Local scanner bookkeeping includes line/token position helpers like `consumeLine`, `updatepos`, `resetpos`, and line buffers used by the original `adv.flex` actions.

## Control Flow
- Initialization comes from `advflex_OpenSource`, which opens a source stream and primes flex state.
- `advflex_GetToken` delegates into `yylex`; the generated DFA loops over input until a rule action returns.
- Token rules update position bookkeeping, set `advflex_currenttoken`, optionally parse integers with `atoi(yytext)`, and return immediately to the caller.
- End-of-file is mapped to `eoftok`; newline handling calls `consumeLine` to maintain line-based error reporting.
- The remainder of the file is standard flex control flow for buffer growth, NUL transitions, EOF handling, and scanner teardown.

## Dependencies
- Standard C headers: `stdio.h`, `string.h`, `errno.h`, `stdlib.h`, plus optional `inttypes.h` for portable integer typedefs.
- Flex-generated runtime conventions and macros.
- The paired Modula-2 declaration file `advflex.def`, which defines the externally visible token names and wrapper procedures.

## Integration Points
- Consumed by the tower project tests as a C implementation behind the Modula-2 `advflex` definition module.
- Shares token enum ordering and exported mutable state with `advflex.def`; any mismatch breaks FFI assumptions.
- Likely linked into a Modula-2 parser or runtime test that repeatedly calls `GetToken` and `GetLineNo`.

## Risks
- Because this is generated code, manual edits are fragile and will be lost if regenerated from `adv.flex`.
- Token meaning depends on enum ordering matching the Modula-2 side exactly.
- Position/error helpers are embedded near generated code; subtle scanner regeneration changes can break local wrapper logic.
- Uses global scanner state, so it is not reentrant or thread-safe.

## Test/Build Signals
- Located under `gm2/projects/pim/run/pass`, so the expected signal is successful build, execution, and tokenization in the tower test.
- The presence of explicit token actions and EOF mapping indicates runtime behavior is what the test validates, not just syntax acceptance.
