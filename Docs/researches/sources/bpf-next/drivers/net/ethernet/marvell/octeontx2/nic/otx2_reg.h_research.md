# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_reg.h

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_reg.h`
- Register-map header defining PF/VF, mailbox, NPA, NIX, LMT, and CN20K-specific CSR offsets/macros.
- Important symbols: `RVU_FUNC_BLKADDR_SHIFT/MASK`, PF/VF mailbox register families, `NPA_LF_*`, `NIX_LF_*`, `LMT_LF_*`, and CN20K mailbox indirection registers like `RVU_MBOX_AF_PFX_ADDR`.
- Dependencies: `rvu_struct.h` for block IDs and related hardware constants.
- Integration role: consumed by `otx2_get_regaddr()` and every interrupt/resource-management path; this file is effectively the internal MMIO ABI for the driver.
- Risks: pure macro layer with no type safety; a wrong constant silently targets the wrong hardware block. Mixed-generation namespaces make it easy to use a CN20K register in a legacy path or vice versa.
- Study notes: the register families are organized by hardware function block, not by feature. Understanding `RVU_FUNC_BLKADDR_*` is key to reading the common register-access helpers.
