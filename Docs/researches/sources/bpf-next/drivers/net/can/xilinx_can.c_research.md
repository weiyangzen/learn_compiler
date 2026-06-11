# Research: sources/bpf-next/drivers/net/can/xilinx_can.c

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/can/xilinx_can.c`
- Purpose: platform `net_device` driver for Xilinx AXI CAN, CAN FD, CANPS, and CANFD PS controllers. It bridges MMIO CAN IP blocks to SocketCAN, NAPI, ethtool stats, runtime PM, reset, and optional PHY transceiver power control.
- Important symbols: `struct xcan_priv` stores CAN core state, register accessors, clocks, reset, ECC counters, and TX queue accounting; `struct xcan_devtype_data` selects per-IP capabilities via flags like `XCAN_FLAG_TX_MAILBOXES`, `XCAN_FLAG_RX_FIFO_MULTI`, `XCAN_FLAG_CANFD_2`. Register/bit definitions cover classic CAN, CAN FD, ECC, and FIFO/mailbox variants.
- Core flow: `xcan_probe()` resolves DT match data and FIFO depths, allocates a CAN netdev, wires clocks/reset/PM, detects register endianness, sets up NAPI, and registers the candev. `xcan_open()/xcan_close()` manage transceiver power, runtime PM, IRQs, reset/start, and queue lifecycle.
- Data path: `xcan_start_xmit_*()` selects FIFO vs mailbox transmit, `xcan_write_frame()` encodes SocketCAN IDs/DLC/data into hardware layout, RX is split between `xcan_rx()` and `xcanfd_rx()`, and `xcan_rx_poll()` drains hardware FIFO under NAPI. Error/state handling is centralized in `xcan_err_interrupt()`, `xcan_state_interrupt()`, and error-state helpers.
- Dependencies/integration: Linux CAN core (`can_priv`, `open_candev`, `can_change_state`, echo SKBs), platform/OF, clk/reset/PHY/PM frameworks, ethtool, and NAPI. OF compatibles pick `xcan_*_data`, and DT properties such as `tx-fifo-depth`, `tx-mailbox-count`, `rx-fifo-depth`, and `xlnx,has-ecc` materially affect behavior.
- Risks/study notes: TX completion accounting is subtle and relies on `TXOK` plus optional `TXFEMP` synchronization to infer how many frames left hardware; that is the main correctness hotspot. FIFO/mailbox mode, CAN FD 1.0 vs 2.0 timing/TDC fields, and endianness switching in probe are worth tracing first. ECC counters intentionally accept a small read/reset race.
