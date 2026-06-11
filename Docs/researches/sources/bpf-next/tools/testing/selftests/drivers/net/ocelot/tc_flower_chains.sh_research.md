# Research: sources/bpf-next/tools/testing/selftests/drivers/net/ocelot/tc_flower_chains.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/ocelot/tc_flower_chains.sh`
- Purpose: tests Ocelot TC flower offload across driver-specific chain numbering for VCAP IS1/IS2/ES0 stages, including VLAN push/pop/modify and skb priority.
- Important symbols/config: chain encoders `IS1()`, `IS2()`, `ES0()`, plus `create_tcam_skeleton()` that programs mandatory GOTO skeleton rules through fixed pipeline stages.
- Integration role: builds the hardware TCAM pipeline explicitly, then installs action rules into the correct lookup chains and validates observable traffic transformations/counters.
- Dependencies: `tc_common.sh`, `lib.sh`, `tcpdump`, `$MZ`, `bridge`, `tc`, `ethtool`.
- Risks: chain numbering is hardware/driver specific and must stay consistent with comments; offload depends on mandatory prior GOTOs being present.
- Study notes: the large pipeline comment is the important conceptual content; this script documents how Linux chains map onto Ocelot VCAP lookup topology.
