# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/reg.h

Source group: `group-002533-0d77d91815c3`
Grouped report: `Docs/researches/groups/group-002533-0d77d91815c3_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/reg.h`
- Purpose: CN20K register-address header for RVU mailbox and NPC extended CSRs.
- Important symbols/config: `RVU_MBOX_*` offsets for CN20K mailbox triggering, `NPC_AF_KPMX_*`/`NPC_AF_KPUX_*` programming addresses, `NPC_AF_MCAM_SECTIONX_CFG_EXT`, and the extended MCAM register builders `NPC_AF_CN20K_MCAMEX_BANKX_*_EXT`.
- Dependencies: includes shared `rvu.h`/`rvu_reg.h`; consumers are primarily `cn20k/npc.c` and `af/mbox.c`.
- Integration role: this file is the address-calculation layer that lets generic AF code program CN20K-specific hardware layouts without hardcoding raw numbers in logic paths.
- Risks: register macros are ABI-critical; any offset mistake directly misprograms hardware. `RVU_MBOX_AF_VFAF_INT_ENA_W1C` is defined twice. Several macros use statement expressions and shift/or math, so call sites assume parameters are side-effect free.
- Study notes: the `_EXT` MCAM registers are the key distinction from older chips; they underpin CN20K’s wider-key and per-bank extended MCAM handling.
