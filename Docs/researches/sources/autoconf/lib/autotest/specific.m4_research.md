# Research: sources/autoconf/lib/autotest/specific.m4

## Purpose
This file adds Autotest macros for third-party testing tools rather than core shell assertions. In the current snapshot it is narrowly focused on Erlang EUnit integration, providing a bridge from an Autotest group into a generated Erlang module and back into Autotest result handling.

## Important APIs/data structures
- `AT_CHECK_EUNIT(MODULE, SPEC, [ERLFLAGS], [RUN-IF-FAIL], [RUN-IF-PASS])`: the only substantive public macro in the file. It is defined with `_AT_DEFINE_SETUP`, so it is valid only within an active `AT_SETUP` block.
- Generated files:
  - `$1.erl`: temporary Erlang source emitted through `AT_DATA`.
  - `$1.result`: one-line status file written by the Erlang VM using `"0"`, `"1"`, or `"77"` to encode pass, fail, or skip.
- Required runtime variables: `ERL`, `ERLC`, and `ERLCFLAGS`, expected to come from `atconfig` via upstream Autoconf Erlang-detection macros.

## Control flow
The macro starts with `AT_SKIP_IF([test ! -f "$ERL" || test ! -f "$ERLC"])`, so the whole check is skipped if the Erlang interpreter or compiler is unavailable. It then emits an Erlang module with `AT_DATA`, where the module’s `test/0` and `test/1` wrappers load `eunit`, execute `eunit:test(TestSpec, Options)`, and persist a numeric result to `$1.result` before stopping the VM.

Back in the shell side, `AT_CHECK(["$ERLC" $ERLCFLAGS -b beam $1.erl])` compiles the generated module. Verbosity is mapped from Autotest to EUnit by setting `at_eunit_options` unless the suite is in quiet mode. The module is then executed with `AT_CHECK(["$ERL" $3 -s $1 test $at_eunit_options -noshell], ...)`, with optional `RUN-IF-FAIL` and `RUN-IF-PASS` hooks passed through to the surrounding `AT_CHECK`. Finally `AT_CAPTURE_FILE([$1.result])` ensures the status file is logged on unexpected failures, and `AT_CHECK([test -f "$1.result" && (exit \`cat "$1.result"\`)])` converts the recorded Erlang result back into the Autotest pass/fail/skip protocol.

## Dependencies
- Relies directly on setup/runtime APIs from `sources/autoconf/lib/autotest/general.m4`: `_AT_DEFINE_SETUP`, `AT_SKIP_IF`, `AT_DATA`, `AT_CHECK`, and `AT_CAPTURE_FILE`.
- Requires an Erlang/OTP installation with the `eunit` library available to the runtime code.
- Expects `ERL`, `ERLC`, and `ERLCFLAGS` to be provided by surrounding configuration machinery, typically `AC_ERLANG_PATH_ERL` and `AC_ERLANG_PATH_ERLC`.

## Integration points
- This file is part of the distributed Autotest macro set and is pulled into the frozen `lib/autotest/autotest.m4f` bundle through `freeze.mk` and `local.mk`.
- It extends the general Autotest DSL rather than standing alone; test authors call `AT_CHECK_EUNIT` inside an `AT_SETUP` body alongside normal Autotest assertions.
- The generated `.erl` and `.result` files live in the current test-group working directory, so they participate in the normal Autotest artifact-capture and cleanup model.

## Risks
- The skip check only verifies that `ERL` and `ERLC` point to existing files; it does not verify they are executable or that `eunit` is installed until runtime.
- `MODULE` names must be unique within a test group. Collisions would overwrite generated source, beam output, or result files and produce misleading diagnostics.
- The shell/Erlang handshake depends on writing `$1.result` successfully. If the VM exits before writing the file, the final `AT_CHECK` reports failure through missing artifact semantics rather than a more specific Erlang error.
- Verbosity mapping is inverted through `at_verbose`’s unusual `:`/empty convention from core Autotest, so edits here need to preserve that contract.

## Test/build signals
- `sources/autoconf/lib/freeze.mk` lists this file inside `autotest_m4f_dependencies`, making it part of the frozen Autotest macro image.
- `sources/autoconf/lib/local.mk` ships it in `dist_autotestlib_DATA`, includes it in tags generation, and applies forbidden-pattern checks.
- The strongest validation signal is exercising Erlang-enabled Autotest groups, because the macro’s real behavior spans M4 expansion, shell execution, Erlang compilation, and EUnit runtime.
