# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_reg.h

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_reg.h`
- Purpose: central register/bitfield map for the RVU AF driver and related hardware blocks (RVU, NPA, NIX, SSO, SSOW, TIM, CPT, NPC, NDC, LBK, APR). It is the low-level ABI that other AF/NIC code uses to compute MMIO offsets.
- Important symbols: large families of offset macros such as `RVU_AF_*`, `NIX_AF_*`, `NPA_AF_*`, `CPT_AF_*`, plus masks like `NIX_AF_LINKX_BASE_MASK`, `NIX_VLAN_ETYPE_MASK`, `APR_LMT_MAP_ENT_*`. Many macros encode indexed register banks by shifting `a/b/c` parameters into block-local address layouts.
- Dependencies: expects Linux bit helpers like `BIT_ULL()`/`GENMASK_ULL()` and integer types like `u64`/`uint64_t` to be visible through includers. Some macros are used directly by `rvu_rep.c`, `rvu_switch.c`, `rvu_sdp.c`, and NIC-side CN10K/CN20K code.
- Integration role: this header is the common contract between mailbox/resource-management logic and actual hardware programming. The queue/context structs in `rvu_struct.h` match many of the admin queue and stats registers defined here.
- Risks: several macros in the prompt look malformed, e.g. `RVU_AF_PFX_BAR4_CFG`, `RVU_AF_PFX_VF_BAR4_ADDR`, `RVU_AF_PFX_VF_BAR4_CFG`, `RVU_AF_PFX_LMTLINE_ADDR` reference `a` without declaring a macro parameter. NPC `NPC_AF_MCAMEX_*` statement-expression macros also hard-code use of a local `rvu` symbol, which tightly couples call sites and makes misuse easy.
- Study notes: read by hardware block family, not top-to-bottom. The naming patterns are consistent: `*_W1S`/`*_W1C` are write-one-set/clear registers; `LFX_*`/`TLx_*`/`MDQX_*` indicate per-LF or per-scheduler-node spaces.
