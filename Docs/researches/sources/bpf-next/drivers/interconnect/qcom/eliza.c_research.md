# Research: sources/bpf-next/drivers/interconnect/qcom/eliza.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/eliza.c`
- Purpose: static RPMh NoC topology description for the Qualcomm Eliza platform family.
- Important symbols/configuration: hundreds of static `qcom_icc_node` instances describe fabric ports, bus widths/channels, QoS boxes, and graph edges; static `qcom_icc_bcm` instances group nodes into BCM resources; `qcom_icc_desc` blocks package per-fabric node arrays plus BCM arrays for `qcom_icc_rpmh_probe`.
- Dependencies/integration: consumes `bcm-voter.h` and unseen RPMh backend definitions from `icc-rpmh.h`; binds many DT compatibles to the same generic RPMh probe/remove pair and uses `.sync_state = icc_sync_state`.
- Risks/study notes: this file is data-heavy rather than algorithm-heavy; correctness hinges on consistency between binding IDs, node arrays, BCM membership, and QoS register offsets. Study it as a topology database feeding shared backend code, not as self-contained logic.
