# Research: sources/bpf-next/tools/testing/selftests/drivers/net/dsa/bridge_locked_port.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/dsa/bridge_locked_port.sh`
Thin wrapper: source local `forwarding.config`, `cd` into `../../../net/forwarding/`, then source the shared script with the same basename. Integration role is parameterizing a generic forwarding test for DSA; risk is that basename/config coupling must stay exact.
