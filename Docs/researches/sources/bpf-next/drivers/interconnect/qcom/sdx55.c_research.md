# Research: sources/bpf-next/drivers/interconnect/qcom/sdx55.c

Source group: `group-002043-c7d95e827c23`
Grouped report: `Docs/researches/groups/group-002043-c7d95e827c23_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/sdx55.c`
- Purpose: RPMh-backed interconnect description for the SDX55 modem-class SoC. It is smaller than phone-class SoCs and exposes only `mc-virt`, `mem-noc`, and `system-noc`.
- Important symbols: nodes such as `acm_tcu`, `qnm_aggre_noc`, `qnm_memnoc`, `qnm_memnoc_pcie`, and the long-fanout SNOC masters (`qhm_qdss_bam`, `qnm_aggre_noc`, `qnm_ipa`, `xm_qdss_etr`) define the reachable control/data paths. BCMs like `bcm_pn*`, `bcm_sn*`, `bcm_sh*` supply vote groupings.
- Dependencies/configuration: relies on `dt-bindings/interconnect/qcom,sdx55.h`, `bcm-voter.h`, and `icc-rpmh.h`. `qnoc_of_match` is limited to three compatible strings, so DT partitioning is correspondingly simple.
- Integration role: a pure data provider to `qcom_icc_rpmh_probe`; each `qcom_icc_desc` names the nodes and BCMs for one logical NoC block.
- Risks: the file is manually duplicated from the common Qualcomm pattern, so link fanout and BCM membership are the main fragility. `bcm_sn7` lists `xm_emac` twice, which is a visible maintenance hazard and may be intentional or a typo, but the file provides no explanation.
- Study notes: SDX55 shows a modem-oriented topology with PCIe and IPA paths split out but without the richer multimedia/display fabrics seen on handset SoCs. It is a good compact example of the RPMh descriptor style.
