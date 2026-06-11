# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/spi.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/spi.c`
- Purpose: SPI transport binding for wl1251, including WSPI reset/wakeup framing, SPI data IO, GPIO-controlled power, IRQ request, and probe/remove.
- Important symbols/config: `wl1251_spi_reset()` sends an all-`0xff` WSPI reset pattern; `wl1251_spi_wake()` builds the 8-byte WSPI init command with CRC7 and byte-swaps it; `wl1251_spi_read()` / `wl1251_spi_write()` construct 32-bit WSPI bus commands around raw transfers.
- Dependencies/integration: depends on SPI core, optional `ti,power` GPIO, regulator `vio`, and the common wl1251 alloc/init paths.
- Risks/study notes: SPI transfers ignore return codes from `spi_sync()`, so transport errors are not propagated upward. Probe failure path calls `ieee80211_free_hw(hw)` instead of `wl1251_free_hw(wl)`, which is safe before full init but bypasses cleanup symmetry.
