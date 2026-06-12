# Research: sources/gcc/gcc/channels.h

## Purpose
`channels.h` declares a small GCC-specific publish/subscribe bundle. It centralizes compiler event channels so other subsystems can subscribe to analyzer events and pass-manager events without hard-wiring those producers and consumers together.

## Important APIs/Data Structures
- `gcc::topics::analyzer_events::subscriber` and `gcc::topics::pass_events::subscriber` are forward declarations for topic-specific subscriber interfaces.
- `gcc::compiler_channels` owns two `pub_sub::channel<...>` members:
  - `analyzer_events_channel`
  - `pass_events_channel`

## Control Flow
The header itself has no executable control flow. Runtime behavior comes from code elsewhere instantiating `compiler_channels`, publishing events into the channels, and registering subscribers that consume those events.

## Dependencies
The only direct dependency is `pub-sub.h`, which supplies the generic channel abstraction. The namespace layout also assumes matching subscriber definitions elsewhere under `gcc::topics`.

## Integration Points
This header is an integration seam between generic pub/sub infrastructure and compiler-specific event topics. Any subsystem that wants passive observation of analyzer or pass execution events can depend on this struct instead of depending directly on producer internals.

## Risks
The main risk is contract drift: the header forward-declares subscriber types but does not define them, so mismatches between channel usage and subscriber interfaces will only surface at compile time elsewhere. Because this is shared infrastructure, topic proliferation or incompatible subscriber expectations can also create hidden coupling.

## Test/Build Signals
Build success depends on `pub-sub.h` and the corresponding topic subscriber definitions staying compatible. There are no local assertions or tests in this header; failures would show up as C++ template/type errors in units that instantiate or publish through `compiler_channels`.
