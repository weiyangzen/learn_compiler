# Research: sources/bpf-next/tools/testing/selftests/net/can/test_raw_filter.c

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/can/test_raw_filter.c`
- Purpose: kselftest-harness fixture validating raw CAN filter semantics for combinations of base ID, `CAN_EFF_FLAG`, and `CAN_RTR_FLAG`.
- Important symbols: `send_can_frames()` emits four frames for one logical testcase; `FIXTURE(can_filters)` owns the CAN RAW socket; `FIXTURE_VARIANT_ADD(...)` enumerates expected receive sets; `TEST_F(can_filters, test_filter)` installs one `struct can_filter`, sends traffic, then verifies exact receive count, ID, testcase marker byte, and flag set.
- Dependencies/integration: depends on a live CAN interface named by `CANIF`, Linux CAN UAPI headers, and `kselftest_harness.h`. The paired shell script creates or configures the interface before execution.
- Risks/study notes: the test enables `CAN_RAW_RECV_OWN_MSGS`, so it is explicitly validating looped-back self-traffic; expectations are exhaustive and table-driven, which makes this file a good reference for raw filter flag semantics.
