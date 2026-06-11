# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/table.h

Source group: `group-002879-983bcba12ef4`
Grouped report: `Docs/researches/groups/group-002879-983bcba12ef4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/table.h`
Extern declaration header for the register/limit tables in `table.c`. It publishes array symbols and lengths for both 8821AE and 8812AE PHY/MAC/RF/AGC/TXPWR datasets so other compilation units can select the correct payload at runtime. Dependencies are only `u32` and the linker-visible objects in `table.c`. Integration role is simple but important: it defines the stable symbol contract between table data and the chip init/config code. Study note: the header exposes raw arrays only; consumers must already know each array’s record format.
