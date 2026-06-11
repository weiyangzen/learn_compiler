# Research: sources/bpf-next/drivers/net/can/rcar/rcar_can.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/rcar/rcar_can.c`
Purpose: Classical Renesas R-Car CAN controller platform driver using FIFO mailbox mode only, integrating with SocketCAN, NAPI RX polling, runtime PM, and platform/of matching.

Important symbols/configuration:
- `struct rcar_can_regs` and `struct rcar_can_priv` define the MMIO layout and per-netdev state.
- Bittiming is constrained by `rcar_can_bittiming_const`; register packing is done in `rcar_can_set_bittiming()`.
- FIFO topology is fixed: RX mailbox 60, TX mailbox 56, depth 4.
- Device tree property `renesas,can-clock-select` chooses `clkp1`, `clkp2`, or external `can_clk`.
- Interrupt bits are split across controller interrupt registers (`ier/isr`) and error registers (`eier/eifr/ecsr`).

Dependencies:
- Linux CAN core (`alloc_candev`, `open_candev`, `can_bus_off`, echo skb helpers).
- NAPI for RX (`rcar_can_rx_poll()`), runtime PM, common clock framework, OF platform probing.

Integration role:
- `probe()` allocates/registers the CAN netdev and wires PM/NAPI.
- `open()/close()` manage PM, clock, IRQ, and controller start/stop.
- `start_xmit()` writes directly into the TX FIFO mailbox window and advances `tfpcr`.
- IRQ top half handles TX completion, error propagation, and RX interrupt deferral to NAPI.

Risks:
- Mode transitions poll `STR_RSTST` with bounded busy loops but do not fail on timeout; state may silently diverge from hardware.
- TX queue accounting assumes FIFO occupancy via `TFUST`; mismatch could stall or overrun echo bookkeeping.
- Register endianness/width caveat in `rcar_can_set_bittiming()` is hardware-specific and easy to break if refactored.
- Error clearing uses inverted bit writes (`writeb((u8)~flag, ...)`), which is hardware-convention dependent.

Study notes:
- Read `rcar_can_start()` and `rcar_can_error()` first; they encode most hardware programming assumptions.
- The driver is classical CAN only and supports only `CAN_CTRLMODE_BERR_REPORTING`.
- Suspend/resume reuses full restart logic rather than preserving partial controller state.
