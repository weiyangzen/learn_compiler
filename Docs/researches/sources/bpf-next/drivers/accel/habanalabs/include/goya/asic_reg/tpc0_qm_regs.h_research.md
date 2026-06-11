# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_qm_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_qm_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC0_QM` queue manager block.

Important symbols/configuration: global registers start at `0xE08000`; producer queue registers span `0xE08060`-`0xE080AC`; completion queue registers follow in `0xE080B0`-`0xE080FC`; CP/LDMA/fence registers are in the `0xE08120` range; PQ/CQ buffer peek registers are at `0xE08300` and `0xE08308`.

Dependencies/integration role: register-address companion to `tpc0_qm_masks.h`. This is the concrete per-engine map for queue submission and completion handling.

Risks: close address proximity between PQ and CQ sub-blocks makes wrong-register writes plausible; the map is very similar to `TPC1/2_QM`, so engine-index mistakes are a practical hazard.

Study notes: the layout is regular enough that a driver likely computes families of operations over these offsets, even though this header itself is fully flattened and literal.
