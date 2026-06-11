# Research: sources/bpf-next/drivers/net/can/bxcan.c

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/bxcan.c`
- Purpose: CAN netdevice driver for STM32 bxCAN controllers, including dual-controller/shared-filter setups and FIFO-based RX offload.
- Important symbols: `struct bxcan_priv`, `struct bxcan_regs`, filter-control register definitions, controller config enum (`BXCAN_CFG_SINGLE`, `..._DUAL_PRIMARY`, `..._DUAL_SECONDARY`), `bxcan_enable_filters()`, `bxcan_chip_start()`, RX/TX/state-change ISRs, and PM suspend/resume handlers.
- Dependencies: Linux CAN core, `can_rx_offload`, platform/OF probing, clock API, `syscon`/`regmap` for shared global filter memory, and `readx_poll_timeout()` for mode transitions.
- Integration role: wraps the bxCAN controller as a CAN netdevice with separate RX/TX/SCE IRQs. Shared filter registers are configured to accept all traffic into FIFO0 for the selected primary/secondary instance.
- Risks: shared filter memory makes multi-instance behavior configuration-sensitive. TX bookkeeping is a simple 3-mailbox head/tail scheme, so queue-stop/wake correctness depends on barriers. Error handling uses controller state plus offload timestamps captured from RX paths.
- Study notes: the filter-management functions are central for understanding multi-controller deployments; the driver otherwise follows a conventional CAN pattern with rx-offload and dedicated IRQ paths.
