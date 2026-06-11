# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_mm.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_mm.sh`
Purpose: test MAC Merge / frame preemption controls through `ethtool --set-mm`, mqprio FP configuration, traffic accounting, verification success/failure, and LLDP-based additional-fragment-size advertisement. Important flows are `manual_with_verification`, `manual_without_verification`, `manual_failed_verification`, `lldp_change_add_frag_size`, and `traffic_test`, which checks standard MAC counters. Dependencies include LLDP (`lldptool`, `lldpad`), tc mqprio FP support, MM ethtool support, and optional PMAC stats; risk note: sleeps drive state convergence instead of events.
