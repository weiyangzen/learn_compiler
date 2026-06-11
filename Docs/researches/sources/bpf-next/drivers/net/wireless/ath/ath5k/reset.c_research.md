# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/reset.c

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/reset.c`
- Purpose: central ath5k hardware reset/power/clock bring-up path. `ath5k_hw_reset()` sequences wakeup, initvals, clock/PHY/PCU/DMA/queue init, EEPROM tuning, and TSF/beacon reset.
- Important symbols: `ath5k_hw_register_timeout()` polls MMIO flags; `ath5k_hw_init_core_clock()` derives `common->clockrate` and programs `AR5K_USEC*` timing/latency fields from band and `ah_bwmode`; `ath5k_hw_set_sleep_clock()` toggles 32 KHz sleep-clock mode using EEPROM crystal capability bits; `ath5k_hw_nic_reset()` and `ath5k_hw_wisoc_reset()` implement PCI/AHB reset flows; `ath5k_hw_set_power_mode()` drives `AR5K_SLEEP_CTL`/`AR5K_STA_ID1`; `ath5k_hw_nic_wakeup()` programs PLL/PHY mode for channel/bwmode.
- Dependencies: `ath5k.h`, `reg.h`, `debug.h`, Linux PCI/platform APIs, register bitfield macros like `AR5K_REG_WRITE_BITS`, EEPROM helpers, and downstream helpers such as `ath5k_hw_write_initvals()`, `ath5k_hw_phy_init()`, `ath5k_hw_pcu_init()`, `ath5k_hw_init_queues()`, `ath5k_hw_dma_init()`.
- Integration role: this is the transition point between abstract channel/opmode requests and concrete MAC/PHY register state. It also preserves selected runtime state across reset (`DCU_SEQNUM`, `TSF`, GPIO/LED state).
- Risks: many chipset/revision-specific magic constants and branchy paths (`AR5210/5211/5212`, RF variants, PCI vs AHB, half/quarter/turbo rates). Failure modes are mostly timeout-driven (`-EAGAIN`, `-EIO`) and can leave partially programmed hardware. Fast-channel change is opportunistic and silently falls back.
- Study notes: follow `ath5k_hw_reset()` top-down; map each branch to chipset families; note that EEPROM commit and post-initval tweaks are separate phases, and 32 KHz sleep clock is intentionally disabled by default due to stability comments.
