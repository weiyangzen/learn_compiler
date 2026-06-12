# Research: sources/automake/lib/Automake/Channels.pm

## Purpose
This module implements the generic diagnostic-channel engine underlying Automake's warnings, errors, fatal exits, buffering, duplicate suppression, and optional ordered queueing.

## Important APIs/data structures
- Exported API includes `register_channel`, `msg`, `exists_channel`, `channel_type`, `setup_channel`, `setup_channel_type`, `dup_channel_setup`, `drop_channel_setup`, `buffer_messages`, `flush_messages`, `setup_channel_queue`, and `pop_channel_queue`.
- Public globals are `$exit_code` and `$warnings_are_errors`.
- Channel definitions live in `%channels`; duplicate suppression uses `%_local_duplicate_messages` and `%_global_duplicate_messages`; delayed output uses `%buffering`, `@backlog`, and the `$partial` accumulator.
- Constants `UP_NONE`, `UP_TEXT`, `UP_LOC_TEXT`, `US_LOCAL`, and `US_GLOBAL` control uniqueness semantics.

## Control flow
Callers first register channels with option hashes merged against `%_default_options`. `msg` validates the channel, merges per-message overrides, optionally buffers by type, then delegates to `_print_message`. `_print_message` formats locations and contexts, handles partial-message chaining, emits a note when warnings are treated as errors, performs duplicate filtering, and either prints directly or enqueues ordered messages. On successful emission, `msg` updates `$exit_code` for error/fatal or promoted-warning channels and exits immediately for fatal messages. Auxiliary routines snapshot and restore channel setups, buffer and flush deferred messages, and support queue-backed ordered output.

## Dependencies
- Requires `Carp`, `Exporter`, and `File::Basename`.
- Integrates with `Automake::Location` objects when passed as message locations.
- Queue support assumes a thread queue interface with `enqueue`/`dequeue`.

## Integration points
`ChannelDefs.pm` layers Automake-specific policies on top of this engine, while many other Automake modules call `msg` indirectly through those wrappers. The module is also responsible for stable exit-code accumulation across the tool.

## Risks
- Duplicate filtering is subtle: using `UP_TEXT` versus `UP_LOC_TEXT` changes whether similar messages at different locations collapse.
- Partial-message chaining stores state globally in `$partial`, so mismatched use across code paths can scramble output formatting.
- Fatal messages cannot be queued or ordered; callers that attempt to do so hit internal exceptions rather than degraded behavior.

## Test/build signals
- Correct signals are behavioral: duplicate suppression counts, buffered-message replay under current channel settings, queue-backed ordered output, and final `$exit_code` reflecting the highest-severity message emitted.
