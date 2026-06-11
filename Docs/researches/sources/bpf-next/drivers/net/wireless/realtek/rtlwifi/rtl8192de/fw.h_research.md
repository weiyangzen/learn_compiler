# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/fw.h

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/fw.h`
Purpose: public declarations for PCIe firmware download and reserved-page setup.

Important symbols/configuration: exports `rtl92d_download_fw()` and `rtl92d_set_fw_rsvdpagepkt()`.

Dependencies/integration: used by `rtl8192de/hw.c`.

Risks/study notes: the function names stay `rtl92d_*` because they wrap shared 8192D firmware behavior for the `rtl8192de` transport.
