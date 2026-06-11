# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/mac.h

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/mac.h`
- Purpose: public declarations for the shared 8192C MAC helper layer used by CU.
- Important symbols: LLT helpers, key/interrupt/QoS/init routines, RX descriptor/firmware structs, and `rtl92c_translate_rx_signal_stuff()`.
- Dependencies: shared kernel and rtlwifi types; local enum `rtl_desc_qsel` is declared elsewhere.
- Integration role: interface consumed by `hw.c`, `trx.c`, and `sw.c`.
- Risks: duplicates descriptor/fwinfo struct layouts that also exist in other headers, so ABI drift is possible.
- Study notes: use this header to identify which `mac.c` functions are expected to be variant-shared.
