# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/farch_regs.h

Source group: `group-002645-df945c291692`
Grouped report: `Docs/researches/groups/group-002645-df945c291692_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/farch_regs.h`
- Purpose: register/bitfield ABI for Falcon A/B and Siena hardware. It defines MMIO register addresses, table strides/row counts, descriptor layouts, event encodings, pseudo-register helpers, and revision-specific field naming.
- Naming scheme: comments define `F<type>_<min-rev><max-rev>_` conventions, where prefixes distinguish registers, fields, and enumerators across Falcon A1, Falcon B0, and Siena A0. This is the core compatibility layer for multi-revision hardware support.
- Important content groups: interrupt registers (`FR_AZ_INT_EN_KER`, `FR_BZ_INT_ISR0`, `FR_AZ_FATAL_INTR_KER`), queue tables (`FR_BZ_RX_DESC_PTR_TBL`, `FR_BZ_TX_DESC_PTR_TBL`, `FR_BZ_EVQ_PTR_TBL`), descriptor update doorbells, filter tables/control (`FR_BZ_RX_FILTER_CTL`, `FR_BZ_RX_FILTER_TBL0`, `FR_CZ_RX_MAC_FILTER_TBL0`, `FR_CZ_TX_MAC_FILTER_TBL0`), descriptor/event formats (`RX_EV`, `TX_EV`, `DRIVER_EV`, `EVENT_ENTRY`, `RX_KER_DESC`, `TX_KER_DESC`), and RSS/indirection resources.
- Integration role: `farch.c` uses these macros pervasively to populate descriptors, decode events, size tables, program queue pointers, push filters, and derive pseudo-register aliases like `FR_AZ_RX_DESC_UPD_DWORD_P0` and `FR_AZ_TX_DESC_UPD_DWORD_P0`.
- ABI relevance: this header is effectively the hardware contract. Macros such as table row counts, field widths, and alternate Falcon/Siena definitions determine how software packs bits into 128-bit CSRs and 64-bit descriptors.
- Pseudo-register helpers at the end are especially important: they collapse split/high-dword access patterns, define aggregate field aliases, and document hardware quirks used by the I/O helpers and datapath code.
- Risks: any wrong field width/offset silently corrupts hardware programming; revision-conditioned aliases can be misused if code assumes a field exists on all chips; the file is large and dense enough that copy/paste errors are hard to detect without hardware validation.
- Study notes: treat this as a lookup table, not narrative code. Focus first on the subsets used by `farch.c`: queue pointer tables, event codes, descriptor formats, filter tables, interrupt registers, and pseudo-register aliases.
