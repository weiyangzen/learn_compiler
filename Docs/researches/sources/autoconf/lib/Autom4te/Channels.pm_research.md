# Research: sources/autoconf/lib/Autom4te/Channels.pm

## Purpose
`Autom4te::Channels` is the core diagnostics engine behind Autoconf's Perl tooling. It registers message channels, formats and deduplicates diagnostics, buffers or queues output, tracks exit status, and enforces fatal-error semantics.

## Important APIs/Data Structures
Core globals are `%channels`, `$exit_code`, `$warnings_are_errors`, `%_local_duplicate_messages`, `%_global_duplicate_messages`, `%buffering`, `@backlog`, and `$partial`. Important constants are `UP_NONE`, `UP_TEXT`, `UP_LOC_TEXT`, `US_LOCAL`, and `US_GLOBAL`. Main APIs are `register_channel`, `msg`, `exists_channel`, `channel_type`, `setup_channel`, `setup_channel_type`, `dup_channel_setup`, `drop_channel_setup`, `buffer_messages`, `flush_messages`, `setup_channel_queue`, `pop_channel_queue`, `reset_local_duplicates`, and `reset_global_duplicates`.

## Control Flow
The normal path is `msg`: validate or remap the channel, merge per-message options over registered defaults, optionally buffer the message, otherwise `_print_message` it, update `$exit_code` for errors/fatals or warning-as-error cases, and `exit` on fatal channels. `_print_message` formats the message, folds in queued partial fragments, emits a one-time "warnings are treated as errors" note when relevant, performs duplicate suppression by chosen scope/key, and either prints directly or enqueues ordered messages. Surrounding helpers snapshot/restore channel setups, batch messages until `flush_messages`, and drive thread-queue output via `_enqueue`/`_dequeue`.

## Dependencies
It depends on core Perl modules `Carp`, `Exporter`, and `File::Basename`. Queue-related APIs assume a thread-queue-like object supporting `enqueue` and `dequeue`, and location-aware formatting assumes objects compatible with the documented `Autom4te::Location` interface.

## Integration Points
`Autom4te::ChannelDefs` builds its named warning/error policy on top of this module. All Autoconf Perl code that emits diagnostics or needs consistent exit-code accumulation ultimately flows through `msg`. Multi-threaded tools can redirect ordered channels into a queue and consume them elsewhere.

## Risks
All diagnostic state is process-global, so nested tools or concurrent consumers can interfere unless they carefully use `dup_channel_setup`/`drop_channel_setup`. Fatal messages `exit` immediately after flushing `STDERR`, which is correct for tooling but hostile to library-style reuse. Duplicate filtering and partial-message accumulation are subtle; incorrect option choices can suppress too much or merge unrelated diagnostics.

## Test/Build Signals
Behavioral signals include correctly formatted `location: message` output, deduplicated warnings, `warnings_are_errors` affecting both exit status and extra note emission, buffered backlog replay after `flush_messages`, and fatal channels exiting with the greatest configured error code seen so far.
