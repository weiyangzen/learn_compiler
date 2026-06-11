# Research: sources/bpf-next/drivers/net/can/grcan.c

Source group: `group-002356-ec1278cee5dc`
Grouped report: `Docs/researches/groups/group-002356-ec1278cee5dc_research.md`

## `sources/bpf-next/drivers/net/can/grcan.c`
- Purpose: full SocketCAN driver for Aeroflex Gaisler GRCAN/GRHCAN controllers, including register definitions, DMA ring management, NAPI RX/TX handling, bit timing, sysfs/module configuration, and recovery for older hardware TX bugs.
- Important symbols/configuration: `struct grcan_registers` maps controller/DMA registers; `struct grcan_dma` and ring helpers (`grcan_ring_add/sub`, `grcan_txspace`) manage cyclic TX/RX buffers; `struct grcan_priv` tracks DMA, echo skb bookkeeping, reset state, and workaround timers; module/sysfs config controls physical interface selects and DMA buffer sizes.
- Dependencies: Linux CAN core, NAPI, DMA coherent allocation, OF/platform probing, sysfs attributes, module params, and endianness-aware MMIO helpers.
- Integration role: `grcan_probe()` reads `freq`, maps registers/IRQ, sanitizes module parameters, and registers a CAN netdev via `grcan_setup_netdev()`. Open allocates DMA rings and echo storage, requests IRQ, starts NAPI, and enables hardware.
- RX/TX/error flow: RX is DMA-ring based and drained in `grcan_poll()`; TX queues directly into the DMA ring with echo skb ownership transferred after bug checks; `grcan_interrupt()` disables RX/TX IRQs and defers data handling to NAPI, while `grcan_err()` translates status/IRQ bits into CAN state transitions and error frames.
- Risks: concurrency is delicate. `priv->lock` protects queue wake/stop, echo index updates, and reset state because running-reset logic can overlap with TX completion; hardware bug mitigation (`need_txbug_workaround`) depends on timers and precise `ONGOING`/pointer interpretation, so regressions here could hang or drop TX silently.
- Study notes: the comments around `eskbp` and “running reset” are essential; they explain the custom echo accounting and why TX queue control cannot rely on simpler CAN helper patterns.
