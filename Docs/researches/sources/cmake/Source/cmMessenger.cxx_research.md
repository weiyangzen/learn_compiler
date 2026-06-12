# Research: sources/cmake/Source/cmMessenger.cxx

## Purpose
Implements formatted diagnostic delivery for CMake, including category labeling, color selection, backtrace presentation, author-warning suppression hints, SARIF logging, and debugger forwarding.

## Important APIs/data structures
- Public methods implemented here: `IssueMessage`, `IssueDiagnostic`, `DisplayMessage`, `PrintBacktraceTitle`, `SetTopSource`.
- Local helpers include `getMessageTypeStr`, `getDiagnosticCategoryStr`, `getMessageColor`, `isAuthorDiagnostic`, `printMessageText`, `displayMessage`, and `PrintCallStack`.
- Uses `cmMessageMetadata` to pass color/title information to `cmSystemTools::Message`.

## Control flow
- `IssueMessage` is a simple wrapper that routes uncategorized messages to `DisplayMessage`.
- `IssueDiagnostic` resolves the effective diagnostic action from either a stored diagnostic context or a fallback state snapshot, then maps it to warning/error emission or suppression.
- `DisplayMessage` builds the final user-facing text:
  preamble,
  immediate backtrace title,
  formatted message text,
  remaining call stack,
  terminal styling/output.
- Non-bootstrap builds also log the message to SARIF; debugger-enabled builds forward the rendered text to the debugger adapter.

## Dependencies
- Depends on `cmDiagnostics`, `cmListFileBacktrace`, `cmStateSnapshot`, `cmDocumentationFormatter`, terminal abstractions, `cmSystemTools`, optional `cmSarifLog`, and optional debugger support.
- Internal-error handling additionally pulls a C++ stack trace from `cmsys::SystemInformation` outside bootstrap mode.

## Integration points
- Serves as the common sink behind `cmMakefile::IssueMessage`, `cmMessageCommand`, and other runtime diagnostics.
- `TopSource` allows backtrace paths to be relativized for clearer output.
- SARIF integration makes this code relevant to machine-readable diagnostics consumers, not just terminal users.

## Risks
- Formatting and path relativization are user-visible compatibility surfaces; small changes can break tests or downstream tooling expectations.
- Diagnostic-context fallback behavior logs a bug-report note when state is unexpectedly missing, so context propagation bugs surface here.
- Internal-error handling mixes message display with stack-trace generation and global error flags.

## Test/build signals
- Coverage should include categorized warnings, fatal/internal errors, author diagnostics, call-stack formatting, `TopSource` relativization, SARIF logging, and debugger forwarding.
- Good signals include correct color/title metadata and the expected suppression-hint text for author diagnostics.
