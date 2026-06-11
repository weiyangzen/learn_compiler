# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu.h

Source group: `group-002536-3af5a3582ba9`
Grouped report: `Docs/researches/groups/group-002536-3af5a3582ba9_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu.h`
- Purpose: central AF header defining core RVU state, hardware/resource data structures, firmware data layout, helper inlines, silicon detection, and exported subsystem APIs.
- Important symbols/configuration: `struct rvu`, `struct rvu_hwinfo`, `struct rvu_block`, `struct rvu_pfvf`, `struct hw_cap`, mailbox/IRQ work structs, firmware blob layout `struct rvu_fwdata`, PF/VF encoding helpers (`rvu_make_pcifunc`, `rvu_get_pf`, masks/shifts), channel helpers, and silicon predicates (`is_rvu_otx2`, `is_cn10kb`, etc.).
- Dependencies/integration: aggregates most AF subsystem headers (`rvu_struct.h`, `mbox.h`, `npc.h`, `ptp.h`, `rvu_reg.h`) and declares the inter-file API surface used across `rvu.c`, `rvu_cgx.c`, `rvu_cn10k.c`, and other unshown subsystem files.
- Risks: this header is effectively ABI for the AF compilation unit set. Fields like `rvu_fwdata` offsets are firmware-coupled; visible code already guards that with `BUILD_BUG_ON` and version/magic checks. Many inline hardware predicates are based on subsystem IDs and revision nibble semantics; maintenance errors here affect broad feature gating.
- Study notes: when reading AF code, keep `struct rvu_pfvf` and `struct rvu_block` open; most mailbox and FLR logic is manipulating those two objects.
