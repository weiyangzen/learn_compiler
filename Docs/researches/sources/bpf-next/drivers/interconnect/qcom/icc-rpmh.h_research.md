# Research: sources/bpf-next/drivers/interconnect/qcom/icc-rpmh.h

Source group: `group-002039-28d6171f28f2`
Grouped report: `Docs/researches/groups/group-002039-28d6171f28f2_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/icc-rpmh.h`
Header defining the RPMh-side data model shared by `icc-rpmh.c` and per-SoC topology files.

Important symbols/configuration: `struct qcom_icc_provider` wraps `struct icc_provider` plus BCM list, node list, voter, QoS `regmap`, and bulk clocks; `struct bcm_db` mirrors command-DB auxiliary data layout; `struct qcom_icc_qosbox` stores per-node QoS programming info with up to `MAX_PORTS` offsets; `struct qcom_icc_node` stores topology metadata, runtime aggregate buckets, BCM backreferences, and a flexible `link_nodes[]` array; `struct qcom_icc_bcm` stores RPMh vote state, scaling, enable masks, keepalive, aux data, and a flexible node list; `struct qcom_icc_desc` is the SoC-facing descriptor consumed by probe, including optional `regmap_config` and `qos_requires_clocks`.

Dependencies and integration: pulls in `dt-bindings/interconnect/qcom,icc.h` for bucket/tag definitions and `linux/regmap.h`. This header is the ABI-like contract between static SoC description tables and the shared RPMh provider.

Risks: several limits are compile-time constants (`MAX_BCM_PER_NODE`, `MAX_PORTS`, etc.) but no bounds enforcement is visible in this header. The flexible-array structs make initialization order and static storage correctness important.

Study notes: when reading SoC files, map every node/BCM/descriptor field back to these structs; most “logic” in those files is data population.
