# Research: sources/bpf-next/drivers/firmware/tegra/bpmp-tegra210.c

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/tegra/bpmp-tegra210.c`
- Purpose: Tegra210 BPMP transport backend using MMIO “atomics”/arbiter semaphore registers plus LIC-triggered doorbells and an RX IRQ.
- Important symbols: channel state macros (`SL_SIGL`, `SL_QUED`, `MA_FREE`, `MA_ACKD`) encode the handshake; `tegra210_bpmp_channel_init()` asks BPMP for each channel base via trigger/result registers and maps a fixed `0x80` window; `rx_irq()` forwards completions to `tegra_bpmp_handle_rx()`.
- Dependencies/integration: uses platform MMIO რეს, IRQs named `"tx"` and `"rx"`, and BPMP SoC channel offsets supplied by the core.
- Risks/study notes: doorbell signaling depends on `irq_retrigger` being implemented by the TX IRQ chip; there is no backend `deinit` or `resume` hook, so reset/recovery is much thinner than the Tegra186 path.
