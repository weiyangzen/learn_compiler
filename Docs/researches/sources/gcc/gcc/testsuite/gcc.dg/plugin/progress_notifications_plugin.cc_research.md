# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/progress_notifications_plugin.cc

## Purpose
This plugin is a toy implementation of compiler progress notifications using GCC’s topic/channel system. It subscribes to pass start and finish events and emits `inform` diagnostics describing pass activity.

## Important APIs/Data Structures
The key data structure is `notification_event_subscriber`, which derives from `gcc::topics::pass_events::subscriber` and overrides `on_message` for `before_pass` and `after_pass`. Important APIs include `g->get_channels().pass_events_channel.add_subscriber`, `inform`, `function_start_locus`, `function_end_locus`, and the `pass->name` and `fun->decl` fields carried by the event objects.

## Control Flow
`plugin_init` registers the global subscriber object with the pass-events channel. During compilation, the subscriber receives `before_pass` and `after_pass` messages; for function-local passes it prints a message tied to the function start or end locus, and for non-function passes it uses `UNKNOWN_LOCATION`.

## Dependencies
The plugin depends on GCC’s plugin API, channel/topic infrastructure, pass metadata, and diagnostic core. It includes `topics/pass-events.h`, `channels.h`, `context.h`, and `tree-pass.h`.

## Integration Points
This file integrates with GCC’s internal pub-sub system rather than the older callback APIs. It is a standalone demonstration plugin that can be paired with any input source to observe pass scheduling.

## Risks
Because it emits an `inform` for every pass event, it can generate extremely verbose output and is suitable mainly for testing/demo use. The topic/channel APIs are also internal and could evolve across GCC revisions.

## Test/Build Signals
The observable signal is a stream of diagnostics like `starting pass ...` and `finished pass ...`, optionally naming the function being processed. Successful plugin load is required for those messages to appear.

