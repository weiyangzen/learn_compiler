# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_aux_masks.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_aux_masks.h`
- Purpose: auto-generated bitfield definitions for Gaudi2 `ARC_FARM_ARC0_AUX` registers.
- Important symbols/config: run/halt request/ack bits, reset-vector and debug-mode fields, ARC/cluster numbering, mapping-window fields for SRAM/PCIe/CFG/HBM/general regions, interrupt status/mask fields, ECC address/syndrome fields, CBU/LBU AXUSER/AXCACHE/LOCK/PROT override fields, DCCM queue control fields, LBW/CBU fork-window controls, ARC region config fields with ASID/MMU/protection bits, ordering-control fields, and miscellaneous scratch/debug counters.
- Dependencies: standalone masks header; pairs directly with `arc_farm_arc0_aux_regs.h`.
- Integration role: makes the ARC0 AUX register block usable by software without hard-coded bit constants, especially for boot, memory mapping, interrupt handling, queue plumbing, and bus attribute overrides.
- Risks: generated names are long and easy to misuse; several registers are repeated families (`CONTEXT_ID_n`, `ARC_REGION_CFG_n`) but masks are shared by suffix convention, so callers must pair them correctly. Typos like `TRMINATE` and `CASHE_RST_DISABLE` are part of the exposed identifier set.
- Study notes: this header is the semantic companion to the AUX register-address file; reading them together reveals the ARC control surface much more clearly than either alone.
