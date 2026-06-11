# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_dpmaif.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_dpmaif.c`
- Purpose: low-level DPMAIF hardware programming for the T7xx data path: interrupt setup, UL/DL queue configuration, BAT/PIT initialization, start/stop, and interrupt decoding.
- Important symbols/configuration: `t7xx_dpmaif_hw_init()` sequences reset, SRAM init, interrupt setup, queue property programming, DL BAT/frag/PIT config, UL DRB config, and init-done signaling. `t7xx_dpmaif_hw_get_intr_cnt()` decodes TX/DL interrupt status into `dpmaif_hw_intr_st_para`.
- Dependencies/integration: tightly coupled to register definitions in `t7xx_reg.h` and public types in `t7xx_dpmaif.h`; higher-level DPMAIF HIF code uses this as its hardware backend.
- Risks/study notes: many flows poll `*_NOT_READY` bits with timeouts; interrupt handling deliberately masks queue-done interrupts before scheduling bottom halves; DL queue setup assumes queue 0 owns shared BAT/frag tables.
