# Research: sources/bpf-next/tools/testing/selftests/hid/run-hid-tools-tests.sh

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/run-hid-tools-tests.sh`
- Purpose: shared shell runner for Python HID suites, with dependency probing and TAP output setup.
- Important symbols/config: `KSELFTEST_SKIP_TEST=4`, required Python modules `pytest`, `pytest_tap`, `hidtools`, optional `PYTEST_XDIST`, and `TARGET` defaulting to `.`.
- Integration/risk/study: this is the environment gatekeeper for all `hid-*.sh` launchers. It deliberately skips rather than fails when userland dependencies are absent, which keeps kernel selftests usable on minimally provisioned systems.
