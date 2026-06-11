# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_common.h

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_common.h`
- Purpose: shared OcteonTX2/CN10K PF/VF definitions for capabilities, mailbox messages, helper MMIO accessors, and device-family tests.
- Important symbols: engine-type enum including `IE`, mailbox message IDs and payload structs, `union otx2_cpt_eng_caps`, helper MMIO wrappers `otx2_cpt_{read64,write64}`, feature probes like `is_dev_cn10ka_ax()` and `cpt_feature_sgv2()`.
- Dependencies: PCI/module/crypto/devlink plus OcteonTX2 AF mailbox headers `rvu.h` and `mbox.h`.
- Integration role: foundational header for control-plane messaging and hardware capability gating across PF/VF/common code.
- Risks: `otx2_cpt_set_hw_caps()` sets CN10K capability bits when `!is_dev_otx2(pdev)`, so callers must understand that “not OTX2” is being treated as newer hardware.
- Study notes: this generation adds richer PF<->VF mailbox messages than the older OcteonTX code and introduces inline IPsec-related config messages.
