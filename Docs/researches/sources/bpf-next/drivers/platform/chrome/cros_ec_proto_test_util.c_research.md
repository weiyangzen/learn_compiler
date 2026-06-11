# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_proto_test_util.c

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_proto_test_util.c`
- Purpose: KUnit mock backend for EC transport and readmem operations.
- Important symbols: `cros_kunit_ec_xfer_mock()` dequeues scripted responses, copies outgoing payloads into `mock->i_data`, injects return/result/data into the caller, then moves the mock to an “out” list for later assertions; `cros_kunit_mock_reset()` reinitializes all global mock state.
- Dependencies/configuration: uses two global `list_head`s as FIFO queues; allocates response buffers with `kunit_kzalloc`; exposes separate counters for `cmd_xfer` and `pkt_xfer` wrappers.
- Integration role: enables deterministic testing of the protocol layer without real EC hardware or bus drivers, including inspection of serialized command structs and payloads.
- Risks: state is entirely global, so tests depend on `cros_kunit_mock_reset()` discipline; `cros_kunit_readmem_mock()` blindly copies `bytes` from `cros_kunit_readmem_mock_data`, so malformed test setup could hide bounds issues.
- Study notes: useful for understanding how tests distinguish transport return value (`ret`), EC command result (`result`), and returned payload (`o_data`).
