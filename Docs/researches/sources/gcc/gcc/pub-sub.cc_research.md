# Research: sources/gcc/gcc/pub-sub.cc

## Purpose
This file is a selftest-focused companion for GCC's lightweight publish-subscribe utility. It does not implement the channel itself; instead, it exercises the template API from `pub-sub.h` under `CHECKING_P`.

## Important APIs/Data Structures
- `selftest::snafu::{paper_jam, out_of_paper, ink_low}`: test message types used to model independent notification topics.
- `selftest::snafu::subscriber`: abstract subscriber interface with one `on_message` overload per message type.
- `test_example()`: the main selftest scenario.
- `pub_sub_cc_tests()`: file-level selftest entry point.

## Control Flow
`test_example()` defines a local `logger` subscriber that appends messages to a string log. It creates three `pub_sub::channel<snafu::subscriber>` instances, checks that empty channels report inactive status through `get_if_active()`, registers one dedicated subscriber per channel plus one shared subscriber across all channels, publishes one message on each channel, and then asserts that each logger observed exactly the expected notifications.

## Dependencies
- Includes `pub-sub.h` for the channel template.
- Selftests are compiled only when `CHECKING_P` is enabled and rely on `selftest.h` plus assertion macros such as `ASSERT_EQ`.
- Uses `std::string` and `std::to_string` for log accumulation.

## Integration Points
- Validates the contract exposed by `pub-sub.h`: subscription registration, `get_if_active()` signaling, publish fan-out, and multi-channel subscription behavior.
- Provides a concrete usage example for future users of the publish-subscribe utility inside GCC subsystems.

## Risks
- Because this file is test-only, it does not protect against runtime issues in non-checking builds.
- The scenario covers straightforward append-only notification delivery but does not exercise unsubscription, iterator invalidation, or subscriber lifetime hazards.

## Test/Build Signals
- `pub_sub_cc_tests()` is the primary signal: if GCC selftests run with checking enabled, this file verifies the example workflow end to end.
- No production code is emitted outside `CHECKING_P`, so normal release builds only check for compile compatibility with the template interface.
