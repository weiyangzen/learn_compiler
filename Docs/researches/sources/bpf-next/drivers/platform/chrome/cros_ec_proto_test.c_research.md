# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_proto_test.c

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_proto_test.c`
- Purpose: KUnit coverage for the protocol helper layer, especially wire formatting, protocol probing, error mapping, event retrieval, feature caching, sensor count fallback, and generic command wrappers.
- Important symbols: `struct cros_ec_proto_test_priv` carries an embedded fake `cros_ec_device`; `cros_ec_proto_test_init()` wires mock transfer callbacks; most tests use `cros_kunit_ec_xfer_mock_add*()` to script EC responses and then inspect recorded request metadata.
- Dependencies/configuration: depends on `cros_ec_proto_test_util.*`, `cros_ec.h`, and the public protocol headers; uses `DEFINE_RAW_FLEX` and fixed private buffers to avoid ad hoc allocation in many tests.
- Integration role: documents expected semantics of the exported helper API better than comments alone. The tests encode the contract around “ret == 0”, error mapping, protocol fallback, retry counts, and event/wake-mask behavior.
- Risks/gaps visible here: coverage is broad for `cros_ec_proto.c`, but it is mock-driven and focused on command semantics, not bus framing; no direct tests here for tracing, concurrency races, or transport implementations like SPI/RPMSG.
- Study notes: the `query_all_*` cases are especially valuable because they show the exact probe sequence and the difference between transport errors, EC result errors, and zero-length/invalid protocol replies.
