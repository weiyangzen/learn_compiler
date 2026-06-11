# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_ipsec.h

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_ipsec.h`
- Purpose: raw CN10K IPsec/CPT ABI header for the NIC driver.
- Important symbols: queue sizing constants (`CN10K_CPT_INST_*`), CPT LF register encodings (`CN10K_CPT_LF_*`), SA format `struct cn10k_tx_sa_s`, CPT instruction/result structs (`cpt_inst_s`, `cpt_res_s`, `cpt_sg_s`), hardware-state enum, and `struct cn10k_ipsec` per-device state.
- Dependencies: Linux types, `RVU_FUNC_BLKADDR_SHIFT`/`BLKTYPE_CPT` from included NIC headers, and `CONFIG_XFRM_OFFLOAD` for real vs stubbed APIs.
- Integration role: shared contract between `cn10k_ipsec.c` and the rest of the NIC driver for CPT instruction building, SA layout, and feature gating.
- Risks: like `rvu_struct.h`, it relies on exact bitfield packing. The register/mask naming is raw and silicon-specific; misuse is easy outside the intended helper functions.
- Study notes: the `#ifdef CONFIG_XFRM_OFFLOAD` block makes the rest of the driver compile away all IPsec work cleanly when the feature is disabled.
