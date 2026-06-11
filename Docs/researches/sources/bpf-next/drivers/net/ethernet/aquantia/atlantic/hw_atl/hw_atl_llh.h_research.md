# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_llh.h

Source group: `group-002393-d1a6661e5084`
Grouped report: `Docs/researches/groups/group-002393-d1a6661e5084_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_llh.h`
- **Purpose:** public declaration surface for the low-level hardware accessors in `hw_atl_llh.c`; it is the typed API higher Atlantic code should include instead of using raw register macros.
- **Important symbols/config:** forward-declares `struct aq_hw_s`; exposes broad families of setters/getters for resets, DMA rings, interrupt moderation, RSS, VLAN/L2/L3-L4 filters, checksum/LRO offloads, traffic shaping, MSM/PTP/MDIO access, and firmware semaphores/scratchpads.
- **Dependencies/integration:** only includes `<linux/types.h>` and keeps the hardware context opaque. It forms the boundary between policy code and the register-map implementation in `hw_atl_llh_internal.h`.
- **Risks/study notes:** the API is very wide and mostly `u32`-typed, so semantics live in naming and comments rather than the type system. Naming is inconsistent in places (`...lswset`, `..._uc_...`, mixed “flr/filter” spellings), which makes grep-based study more reliable than guessing patterns. In the visible subset, some declared MAC MSM counter readers do not appear in `hw_atl_llh.c`, so completeness depends on code outside the prompt or stale declarations.
