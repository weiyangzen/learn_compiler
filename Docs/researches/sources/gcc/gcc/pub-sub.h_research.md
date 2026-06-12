# Research: sources/gcc/gcc/pub-sub.h

## Purpose
This header defines a minimal publish-subscribe channel template for loosely coupled notifications inside GCC.

## Important APIs/Data Structures
- `template <typename Subscriber> class channel`: generic channel keyed by a subscriber interface type.
- `using subscriber = Subscriber`: local alias for the subscriber type.
- `using subscription = typename std::list<subscriber *>::iterator`: opaque handle returned from subscription registration and later passed to unsubscription.
- `get_if_active()`: returns `this` when the channel has at least one subscriber and `nullptr` otherwise.
- `publish(const Message &m)`: iterates current subscribers and dispatches `sub->on_message(m)`.
- `add_subscriber(subscriber &s)`: appends a subscriber pointer to the internal list and returns its iterator.
- `unsubscribe(subscription s)`: removes the stored list node corresponding to the iterator handle.
- `std::list<subscriber *> m_subscribers`: preserves stable iterators for subscription handles.

## Control Flow
The channel has simple synchronous behavior. Clients register subscribers through `add_subscriber`, optionally probe whether the channel is active with `get_if_active`, and publish typed messages through `publish`, which directly invokes subscriber callbacks in list order. Removal occurs through `unsubscribe`.

## Dependencies
- Uses `std::list` semantics for stable iterators and cheap insertion/removal by handle.
- Assumes the subscriber type provides compatible `on_message` overloads for the published message types.
- Has no GCC-specific runtime dependencies beyond whatever translation unit includes the necessary standard-library declarations.

## Integration Points
- `pub-sub.cc` selftests instantiate this template and validate its expected behavior.
- The API is generic enough to embed into other GCC components that need in-process event broadcasting without introducing a heavyweight observer framework.

## Risks
- Subscriber lifetime is external; the channel stores raw pointers, so publishing after a subscriber is destroyed would be unsafe.
- Delivery is synchronous and unguarded; re-entrant modifications from within `on_message` callbacks could be tricky depending on caller discipline.
- `unsubscribe` relies on list-iterator validity. Mismanaged or stale subscription handles would be undefined behavior.

## Test/Build Signals
- Template correctness is partly validated by successful instantiation in `pub-sub.cc`.
- The `CHECKING_P` selftest covers empty/non-empty state detection and multi-subscriber delivery, but not error paths or lifecycle corner cases.
