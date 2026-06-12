# Research: sources/cmake/Source/cmMessageType.h

## Purpose
Defines shared enums that classify message severity and logging detail across the CMake runtime.

## Important APIs/data structures
- Top-level `enum class MessageType` with `UNDEFINED`, `FATAL_ERROR`, `INTERNAL_ERROR`, `MESSAGE`, `WARNING`, and `LOG`.
- Namespace `Message` contains:
  `enum class LogLevel` from `LOG_UNDEFINED` through `LOG_TRACE`,
  `enum class CheckType` with `CHECK_START`, `CHECK_PASS`, `CHECK_FAIL`.

## Control flow
- This header does not execute logic; it standardizes the vocabulary used by message-producing and message-routing components.

## Dependencies
- Only `cmConfigure.h` is required.

## Integration points
- Shared by `cmMessageCommand`, `cmMessenger`, and any other component that routes errors, warnings, notices, status lines, or debug traces.
- `CheckType` specifically supports the `message(CHECK_...)` command variants.

## Risks
- Enum changes would ripple broadly through switch statements and persisted behavior assumptions.
- `MESSAGE` versus `LOG` and the separate `LogLevel` namespace can be confusing if new call sites mix the abstractions incorrectly.

## Test/build signals
- Build signals include exhaustive switch coverage in consumers.
- Regression tests should confirm that user-facing message modes still map to the intended severity and log-filter semantics.
