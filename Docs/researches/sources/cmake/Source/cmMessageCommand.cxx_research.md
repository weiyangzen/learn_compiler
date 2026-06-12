# Research: sources/cmake/Source/cmMessageCommand.cxx

## Purpose
Implements the `message()` CMake command, including severity selection, log-level filtering, configure-log emission, check-state helpers, indentation/context formatting, and fatal-error signaling.

## Important APIs/data structures
- Main entry point: `cmMessageCommand`.
- Local helpers: `IndentText`, `ReportCheckResult`, and bootstrap-gated `WriteMessageEvent`.
- Uses `MessageType`, `Message::LogLevel`, and `Message::CheckType` from `cmMessageType.h`.
- Interacts with temporary `cmMakefile::DiagnosticPushPop` and policy/diagnostic state adjustments for deprecation handling.

## Control flow
- Parses the first argument as a message mode such as `SEND_ERROR`, `FATAL_ERROR`, `WARNING`, `AUTHOR_WARNING`, `CHECK_START`, `CHECK_PASS`, `CHECK_FAIL`, `STATUS`, `VERBOSE`, `DEBUG`, `TRACE`, `NOTICE`, `DEPRECATION`, or `CONFIGURE_LOG`.
- For `AUTHOR_WARNING` and `DEPRECATION`, it resolves diagnostic policy/action state before deciding whether to ignore, warn, or escalate to an error.
- It filters ordinary log output against `mf.GetCurrentLogLevel()`.
- Text is concatenated from the remaining arguments, optionally indented with `CMAKE_MESSAGE_INDENT` and `CMAKE_MESSAGE_CONTEXT`.
- Delivery path depends on level:
  warning/error goes through `cmMessenger`,
  notice uses `cmSystemTools::Message`,
  status/check levels use `DisplayStatus` and manipulate the “check in progress” stack,
  verbose/debug/trace also use `DisplayStatus`.
- Fatal forms set the global fatal-error flag after output.

## Dependencies
- Depends on `cmMakefile`, `cmMessenger`, `cmDiagnostics`, `cmPolicies`, `cmConfigureLog`, `cmSystemTools`, and optionally the debugger adapter.
- Uses `cmList` and `cmRange` to assemble context and message text.

## Integration points
- Central runtime messaging surface for CMake scripts and modules.
- `CONFIGURE_LOG` integrates with configure-log serialization.
- Check-related modes coordinate with `cmake` instance state used by probing modules.
- Debugger hooks receive message output when enabled.

## Risks
- Behavior is highly stateful: current log level, policy state, diagnostic settings, check stack, and message context all influence output.
- The command mixes user-visible messages with developer diagnostics, so category or escalation regressions can affect compatibility and CI behavior.
- The deprecation path explicitly bridges old variable semantics under `CMP0218`, making policy changes sensitive.

## Test/build signals
- Coverage should include each message mode, log-level suppression, indentation/context expansion, configure-log events, check stack behavior, deprecation escalation, author-warning suppression, and debugger integration when compiled.
- Good build signals are correct fatal/nonfatal flag behavior and stable formatting across multiline messages.
