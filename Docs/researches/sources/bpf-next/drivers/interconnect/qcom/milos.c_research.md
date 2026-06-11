# Research: sources/bpf-next/drivers/interconnect/qcom/milos.c

Source group: `group-002039-28d6171f28f2`
Grouped report: `Docs/researches/groups/group-002039-28d6171f28f2_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/milos.c`
RPMh NoC description for Qualcomm Milos. Like `kaanapali.c`, this is declarative topology data, but it uses named `qcom_icc_qosbox` variables and forward declarations to manage a large graph.

Important symbols/configuration: separate `*_qos` objects define register offsets and priorities, then get attached to `qcom_icc_node` definitions; nodes are grouped into fabrics such as `milos_aggre1_noc`, `milos_aggre2_noc`, `milos_cnoc_cfg`, `milos_gem_noc`, `milos_mmss_noc`, `milos_pcie_anoc`, and `milos_system_noc`; BCM groups (`bcm_cn0`, `bcm_sh1`, `bcm_sn*`, etc.) define RPMh voting domains, keepalive behavior, and enable masks. Some descriptors, such as `milos_aggre1_noc` and `milos_lpass_ag_noc`, provide nodes and QoS mapping without any BCM list.

Dependencies and integration: depends on `icc-common.h`, `icc-rpmh.h`, `bcm-voter.h`, and `qcom,milos-rpmh.h`. Runtime ownership again sits in the shared RPMh probe/remove path.

Risks: the forward-declaration-heavy structure makes it easy to introduce topology/link mistakes during edits. BCM coverage is selective, so some fabrics appear purely topological from this file’s perspective. QoS data is still manually synchronized with regmap ranges and fabric layout.

Study notes: Milos is a good contrast with Kaanapali because it shows the same provider model with a different fabric split, extra CNOC configuration targets, and dual PCIe masters.
