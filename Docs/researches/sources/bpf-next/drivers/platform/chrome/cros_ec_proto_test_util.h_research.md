# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_proto_test_util.h

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_proto_test_util.h`
- Purpose: declarations for the KUnit EC mock helpers and the recorded mock object layout.
- Important symbols: `struct ec_xfer_mock` stores both captured input (`msg`, `i_data`) and scripted output (`ret`, `result`, `o_data`, `o_data_len`); exported globals control default behavior and counters.
- Dependencies/configuration: includes `cros_ec_proto.h`; the flexible `struct cros_ec_command msg` is intentionally last in `ec_xfer_mock`.
- Integration role: shared contract between the tests and the mock implementation.
- Risks: naming is slightly misleading because `msg` holds a copied request header while `i_data` carries payload separately; consumers must understand that `msg` alone does not include copied `data`.
- Study notes: read alongside `cros_ec_proto_test_util.c`; this header is small but defines the observation model used by all protocol tests.
