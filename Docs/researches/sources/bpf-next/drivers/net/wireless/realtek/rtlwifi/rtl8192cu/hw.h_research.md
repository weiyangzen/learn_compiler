# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/hw.h

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/hw.h`
- Purpose: CU hardware constants and public hardware-operation prototypes.
- Important symbols: page-budget constants (`TX_TOTAL_PAGE_NUMBER`, `CHIP_*_PAGE_NUM_*`), board-type enums/macros, `RTL92C_DRIVER_INFO_SIZE`, and exported init/control functions.
- Dependencies: local register values/macros referenced from `hw.c`; shared rtlwifi types.
- Integration role: public interface for the CU hardware backend.
- Risks: many page-allocation constants are board/chip-cut specific and easy to misuse; `IS_HIGHT_PA` is misspelled and repeated through the codebase.
- Study notes: the page constants line up with `_rtl92cu_init_queue_reserved_page()` logic in `hw.c`.
