# Research: sources/distcc/src/mon.h

## Purpose
- Defines the public monitoring interface for distcc and documents how external monitor programs are expected to consume it.

## Important APIs/Data Structures
- Declares `dcc_mon_poll`, `dcc_task_state_free`, `dcc_history_push`, `dcc_history_new`, and a disabled `dcc_mon_setup_notify`.
- Defines `struct dcc_history`, a circular buffer of `enum dcc_phase` values.
- The large block comment explains the intended use of `struct dcc_task_state` records and the polling lifecycle.

## Control Flow
- As documented here, callers repeatedly poll for a linked list of current tasks, process/display it, and free the list.
- History helpers are intended for monitors that want to retain short-term phase transitions between polls.

## Dependencies
- Assumes `struct dcc_task_state` and `enum dcc_phase` are defined elsewhere before use.
- Documentation references `exitcode.h` and an unlisted `state.h` as related public surfaces.

## Integration Points
- Shared contract for `mon.c`, `history.c`, `mon-text.c`, and `mon-gnome.c`.
- Also functions as developer-facing documentation for third-party monitor authors.

## Risks
- The comment explicitly warns that the linked-against interface is not guaranteed to stay source/binary compatible across releases.
- The disabled notification API suggests partially supported features that could confuse integrators.

## Test/Build Signals
- High-value header because it doubles as API documentation.
- Monitoring tools compiling against distcc depend on this contract staying coherent with the implementation.
