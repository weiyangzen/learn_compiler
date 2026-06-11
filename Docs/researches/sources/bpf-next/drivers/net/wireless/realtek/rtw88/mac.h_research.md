# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/mac.h

Source group: `group-002881-c147f042eda8`
Grouped report: `Docs/researches/groups/group-002881-c147f042eda8_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/mac.h`
- Purpose: public MAC-layer constants and function declarations.
- Important symbols: FIFO/memory sizing constants (`C2H_PKT_BUF`, `REPORT_BUF`, reserved-page counts), OCP base addresses for ROM/IMEM/DMEM/EMEM, and `cut_version_to_mask()`.
- Integration role: shared contract for power sequencing, firmware download, MAC init, queue flushing, FIFO info, and DDMA-to-firmware helpers implemented in `mac.c`.
- Study notes: constants here are directly consumed by firmware download and reserved-page layout code, so changes have cross-file impact with `fw.c`.
