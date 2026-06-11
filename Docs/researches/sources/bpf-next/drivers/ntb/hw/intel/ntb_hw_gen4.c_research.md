# Research: sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen4.c

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen4.c`
Implements Gen4/Gen5/Gen6 Intel NTB specialization, mainly for ICX/SPR-style B2B hardware with MMIO-resident link control/status and newer translation rules.

- `gen4_reg`, `gen4_pri_reg`, `gen4_b2b_reg`, and `gen4_sec_xlat` define the register model used by the shared Intel NTB core.
- `get_ppd0` abstracts the training-control register offset difference between Gen4/Gen5 and Gen6.
- `gen4_poll_link` must first acknowledge `DLLSCS` in `GEN4_SLOTSTS` before clearing the link interrupt bit, then refreshes cached `lnk_sta` from MMIO rather than PCI config space.
- `gen4_init_ntb` hardcodes B2B assumptions in visible code: it sets counts, chooses pri/b2b register blocks, calls `gen4_setup_b2b_mw`, and unmasks valid doorbells.
- Topology decode is split between `gen4_ppd_topo` and `spr_ppd_topo` because SPR/GNR/DMR use different PPD bit encodings.
- `gen4_init_dev` sets generation-specific errata flags (`NTB_HWERR_BAR_ALIGN`, `NTB_HWERR_LTR_BAD` on ICX), reads PPD1 from MMIO, initializes NTB state, and forces initial link-disable in `GEN4_LINK_CTRL_OFFSET`.
- `intel_ntb4_mw_set_trans` adds `bar2_idx` programming for BAR-alignment-constrained hardware; when alignment errata do not apply, address alignment relaxes to `PAGE_SIZE`.
- `intel_ntb4_link_enable`/`intel_ntb4_link_disable` manage LTR programming, snoop bits, link-disable state, and explicit start of link training through PPD0.
- `intel_ntb4_mw_get_align` exposes generation-specific alignment rules to the NTB API.
- `intel_ntb4_ops` largely reuses Gen3 DB operations and common SPAD/MW helpers, showing strong continuity across later generations.
- Risks: topology support is narrower than the generic NTB API surface suggests; visible code handles B2B only. Link bring-up depends on PPD link-training state and LTR programming, so ordering matters. ICX errata alter both alignment and LTR behavior.
- Study notes: this file is best read as “Gen3 semantics plus MMIO link control and stricter hardware quirks,” not a full architectural rewrite.
