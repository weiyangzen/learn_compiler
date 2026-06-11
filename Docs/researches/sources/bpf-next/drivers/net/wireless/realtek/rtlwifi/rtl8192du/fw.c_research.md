# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/fw.c

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/fw.c`
- Purpose: firmware download/bootstrap path for 8192DU.
- Important symbols/config: `rtl92du_download_fw`, firmware-header parsing via `GET_FIRMWARE_HDR_*`, optional 32-byte header skip, MCU self-reset if RAM code is already running, and shared helpers `rtl92d_enable_fw_download`, `rtl92d_write_fw`, `rtl92d_fw_free_to_go`, `rtl92d_fw_init`.
- Dependencies: shared rtl8192d firmware-common APIs and register definitions, plus firmware buffer ownership from the surrounding driver.
- Integration role: called during USB hardware initialization before normal firmware command traffic starts.
- Risks: assumes the in-memory firmware buffer is already loaded and sized correctly; always calls `rtl92d_fw_init` on exit, even after the “already downloaded” path.
- Study notes: this file is a compact wrapper around common rtl8192d firmware transport logic.
