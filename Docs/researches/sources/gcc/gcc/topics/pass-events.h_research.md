# Research: sources/gcc/gcc/topics/pass-events.h

## Purpose

`topics/pass-events.h` defines the type contract for publish/subscribe messages about GCC optimization passes. It is a narrow interface file: it names the event payloads and the abstract subscriber API, but leaves topic transport and dispatch machinery to `pub-sub.h` and its consumers.

## Important APIs/Data Structures

- Namespace: `gcc::topics::pass_events`.
- Event payloads:
  - `before_pass { opt_pass *pass; function *fun; }`
  - `after_pass { opt_pass *pass; function *fun; }`
- `subscriber`: abstract base class with:
  - virtual destructor
  - `on_message(const before_pass &)`
  - `on_message(const after_pass &)`

## Control Flow

This header contains no executable control flow. Its design implies a simple event lifecycle around optimization pass execution:

1. A publisher creates either a `before_pass` or `after_pass` message.
2. The message carries the pass object and current function context.
3. Dispatch code calls the corresponding virtual `subscriber::on_message` overload on registered listeners.

The split between `before_pass` and `after_pass` suggests symmetrical hooks around pass execution rather than a generic tagged message type.

## Dependencies

- `pub-sub.h` for the underlying pub/sub framework.
- Forward-visible types `opt_pass` and `function`, expected to be available through transitive includes or prior declarations in the GCC build context.

## Integration Points

- The file is clearly meant to be consumed by pass manager infrastructure and by observers interested in pass scheduling or pass effects.
- Subscribers can use the `opt_pass *` pointer to inspect which pass is running and `function *` to scope the event to a specific function.
- The topic lives in a dedicated namespace, keeping it separate from other GCC event streams.

## Risks

- The payload stores raw pointers only. Subscribers must assume the publisher controls lifetime and must not retain pointers past safe scope without extra guarantees.
- There is no error-handling or filtering contract here; subscriber side effects, ordering, and failure behavior are delegated entirely to the pub/sub implementation and callers.
- This interface is function-centric. It may be insufficient for whole-unit or IPA passes unless publishers define a convention for `fun` values.

## Test/Build Signals

- Build success depends on `pub-sub.h` and the availability of `opt_pass`/`function` declarations in including translation units.
- Runtime signal would come from pass-manager instrumentation paths that publish `before_pass` and `after_pass` events, but this header itself contains no local assertions or diagnostics.
