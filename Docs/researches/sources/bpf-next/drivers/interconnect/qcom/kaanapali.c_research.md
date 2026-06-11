# Research: sources/bpf-next/drivers/interconnect/qcom/kaanapali.c

Source group: `group-002039-28d6171f28f2`
Grouped report: `Docs/researches/groups/group-002039-28d6171f28f2_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/kaanapali.c`
SoC-specific RPMh NoC description for Qualcomm Kaanapali. The file is almost entirely static topology, QoS, BCM, and device-tree match data.

Important symbols/configuration: hundreds of `static struct qcom_icc_node` entries define endpoints, transit nodes, and links; QoS-programmable masters embed inline `const struct qcom_icc_qosbox` objects with port offsets and priority settings; `bcm_*` objects group nodes into RPMh Bus Clock Managers with `enable_mask`, `keepalive`, or custom `vote_scale`; per-fabric `qcom_icc_desc` objects such as `kaanapali_aggre_noc`, `kaanapali_gem_noc`, `kaanapali_mmss_noc`, and `kaanapali_system_noc` provide node arrays, BCM arrays, optional `regmap_config`, and `qos_requires_clocks` for fabrics that need clocks during QoS programming.

Dependencies and integration: depends on `icc-rpmh.h`, `bcm-voter.h`, Linux ICC APIs, and the DT binding header `qcom,kaanapali-rpmh.h`. The platform driver delegates all runtime behavior to `qcom_icc_rpmh_probe()`/`qcom_icc_rpmh_remove()`.

Risks: correctness is table-driven and fragile; link arrays, node indices, BCM membership, QoS port offsets, and `max_register` bounds must all stay consistent by hand. QoS-bearing fabrics that set `qos_requires_clocks` rely on clock discovery working at probe time.

Study notes: useful as a reference for the RPMh descriptor style. Compare its inline QoS literals and broad multi-fabric coverage against `milos.c`, which uses named `qosbox` objects more heavily.
