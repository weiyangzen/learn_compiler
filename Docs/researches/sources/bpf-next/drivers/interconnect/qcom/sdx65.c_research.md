# Research: sources/bpf-next/drivers/interconnect/qcom/sdx65.c

Source group: `group-002043-c7d95e827c23`
Grouped report: `Docs/researches/groups/group-002043-c7d95e827c23_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/sdx65.c`
- Purpose: SDX65 RPMh interconnect topology; structurally close to `sdx55.c` but with updated widths, node sets, and BCM group definitions.
- Important symbols: `llcc_mc`, `acm_tcu`, `qnm_snoc_gc`, `qnm_aggre_noc`, `qnm_memnoc`, `qnm_memnoc_pcie`, and the system-facing masters/slaves in `sdx65_system_noc`. `bcm_pn0` is notable because it groups a large set of config/service nodes with `keepalive = true`.
- Dependencies/configuration: same RPMh stack as SDX55, but `dt-bindings/interconnect/qcom,sdx65.h` defines a different ABI index set. Matching uses `qcom,sdx65-mc-virt`, `-mem-noc`, and `-system-noc`.
- Integration role: feeds the common RPMh probe with three NoC descriptors; the common code handles registration, path lookup, and vote programming.
- Risks: another large declarative graph with no local validation. Differences from SDX55 are subtle enough that copy/paste drift is a real concern, especially around bus widths, channel counts, and BCM keepalive behavior.
- Study notes: compared with SDX55, this file removes some peripheral/config nodes and rebalances SNOC/PN BCMs. It is useful for spotting how Qualcomm variants evolve without changing the overall driver architecture.
