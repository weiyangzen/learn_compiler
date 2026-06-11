# Research: sources/bpf-next/drivers/clk/bcm/clk-bcm21664.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-bcm21664.c`
Purpose: Broadcom BCM21664 KONA clock description, entirely data-driven around CCU/peripheral definitions and early DT registration callbacks. Important symbols: `frac_1m_data`, `hub_timer_data`, many `peri_clk_data` instances, `root_ccu_data` / `aon_ccu_data` / `master_ccu_data` / `slave_ccu_data`, and final `CLK_OF_DECLARE` hooks. Dependencies: `clk-kona.h` macros (`KONA_CCU_COMMON`, `KONA_CLK`, `HW_SW_GATE`, `SELECTOR`, `DIVIDER`, `TRIGGER`, `FRAC_DIVIDER`) and DT binding IDs from `bcm21664.h`. Integration/risk/study notes: the file does not implement algorithms; it encodes register topology for `kona_dt_ccu_setup()`, so correctness hinges on offsets/bitfields matching hardware and clock IDs matching the DT binding enum.
