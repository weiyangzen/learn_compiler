# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/sw.h

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/sw.h`
- Purpose: exports the global spinlocks shared across 8192DE source files.
- Important symbols/config: `globalmutex_power`, `globalmutex_for_fwdownload`, `globalmutex_for_power_and_efuse`.
- Dependencies: definitions live in `sw.c`; users include this header for cross-file synchronization.
- Integration role: provides coarse driver-wide locking for multi-MAC power and firmware/efuse paths.
- Risks: global locks imply wide critical sections and hidden coupling; correctness depends on consistent lock discipline across files not shown here.
- Study notes: these locks matter most when reading dual-MAC power-on/off code in `phy.c` and `hw.c`.
