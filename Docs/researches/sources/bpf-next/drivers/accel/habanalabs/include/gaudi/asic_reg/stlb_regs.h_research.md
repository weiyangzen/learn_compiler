# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/stlb_regs.h

Source group: `group-000996-a0fece11c2de`
Grouped report: `Docs/researches/groups/group-000996-a0fece11c2de_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/stlb_regs.h`
Auto-generated MMIO register map for a separate Gaudi hardware block named `STLB`, likely a shared/system TLB-related unit based on symbol names. Unlike the SIF router headers, this file is short and has a compact control-oriented register set rather than large replicated tables.

Important symbols cluster around invalidation, caching, and lookup behavior: `CACHE_INV`, `CACHE_INV_BASE_*`, `INV_ALL_*`, `INV_PS`, `INV_CONSUMER_INDEX`, `INV_HIT_COUNT`, `INV_SET`; feature/config registers like `STLB_FEATURE_EN`, `STLB_AXI_CACHE`, `HOP_CONFIGURATION`, `MEM_CACHE_CONFIG`, `MEM_L0_CACHE_CFG`, `MEM_READ_ARPROT`; lookup/list controls `LINK_LIST_LOOKUP_MASK_*` and `LINK_LIST`; and threshold/interrupt handling via `SET_THRESHOLD_HOP{0..4}` and `MULTI_HIT_INTERRUPT_{CLR,MASK}`. The split base/mask registers (`*_49_40`, `*_39_8`, etc.) show that software must assemble wide physical addresses across multiple MMIO words.

Integration role: this header exposes the programming surface for cache/TLB invalidation and lookup behavior inside the Gaudi driver stack. There are no direct code dependencies beyond inclusion by MMIO-manipulating C files, but the file is ABI-critical because these constants define hardware-visible control points. Main risks are mishandling split-address programming, misunderstanding invalidation sequencing, and overlooking interrupt/threshold registers that may need coordinated setup. Study note: this file is much easier to reason about functionally than the SIF router headers; start with the invalidation flow and the wide-address register pairs.
