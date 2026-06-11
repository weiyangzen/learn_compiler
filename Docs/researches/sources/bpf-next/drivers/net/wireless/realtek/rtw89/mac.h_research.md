# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/mac.h

Source group: `group-002895-b0cbd688993b`
Grouped report: `Docs/researches/groups/group-002895-b0cbd688993b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/mac.h`
- Purpose: central MAC-layer contract/header for `rtw89`, defining register-space constants, memory-map selectors, DLE/HFC quota types, firmware C2H classes/functions, power/error enums, and the `rtw89_mac_gen_def` vtable that abstracts AX vs BE MAC implementations.
- Important symbols/configuration:
  - Memory/layout constants: `MAC_MEM_DUMP_PAGE_SIZE_AX/BE`, many `*_BASE_ADDR*`, `enum rtw89_mac_mem_sel`, `rtw89_mac_mem_base_addrs()`.
  - Hardware control enums: `rtw89_mac_hwmod_sel`, `rtw89_mac_fwd_target`, DLE port/queue/quota enums, WoW/firmware/C2H status enums, `mac_ax_err_info`.
  - Per-chip ops surface: `struct rtw89_mac_gen_def` contains init, DLE/HFC, firmware download, efuse, scan offload, coexistence, beamforming, power, and debug hooks.
  - Shared data shapes: `rtw89_pwr_cfg`, `rtw89_cpuio_ctrl`, `rtw89_mac_dle_dfi_*`, `rtw89_mac_size_set`, `rtw89_mac_ax_coex`, `rtw89_mac_ax_plt`.
  - Inline register helpers normalize band/port addressing: `rtw89_mac_reg_by_idx()`, `rtw89_*_port*()`, `rtw89_write16_idx()`, `rtw89_write32_idx()`.
  - TX-report helpers: `rtw89_tx_rpt_init()`, `rtw89_tx_rpt_skb_add()`, `rtw89_tx_rpt_skbs_purge()` manage firmware TX status sequencing and overflow fallback.
- Dependencies:
  - Includes `core.h`, `fw.h`, `reg.h`.
  - Assumes `struct rtw89_dev`, `chip->mac_def`, `chip->ops`, Linux `sk_buff`, atomic/spinlock helpers, and many external functions such as `rtw89_write32*()`, `rtw89_fw_c2h_purge_obsoleted_scan_events()`.
- Integration role:
  - This is the common ABI between generic MAC code and generation-specific backends like `rtw89_mac_gen_be`.
  - `mac80211.c` and other core code call the inline wrappers/prototypes here, while chip backends populate `rtw89_mac_gen_def`.
- Risks:
  - Heavy reliance on hardcoded register offsets, bit masks, and chip IDs; mistakes here propagate broadly.
  - Multiple enums encode firmware/hardware protocols; mismatches with firmware or silicon revisions are high risk.
  - `rtw89_mac_chk_preload_allow()` is hard-disabled, so preload paths exist but are currently globally suppressed.
  - TX report queue overflow intentionally drops the old skb when sequence slots collide.
- Study notes:
  - Start with `rtw89_mac_gen_def`; it is the real map of what a chip backend must implement.
  - Then trace inline helpers used by higher layers, especially band/port helpers and TX-report helpers.
  - For backend behavior, compare this header’s function pointers/prototypes with `mac_be.c`.
