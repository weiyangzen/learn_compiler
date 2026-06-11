# Research: sources/bpf-next/drivers/net/can/rcar/rcar_canfd.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/rcar/rcar_canfd.c`
Purpose: Renesas R-Car CAN FD driver supporting both CAN FD mode and classical-only mode across several SoC generations with significant register-map and feature variation.

Important symbols/configuration:
- `struct rcar_canfd_global` holds controller-wide resources; `struct rcar_canfd_channel` represents each netdev/channel.
- `struct rcar_canfd_hw_info` abstracts SoC differences: register offsets, bit shifts, channel count, IRQ topology, clock post-divider, shared register behavior.
- OF properties:
  - `renesas,no-can-fd` forces classical-only mode.
  - `renesas,fd-only` requests FD-only behavior when supported.
- FIFO allocation is fixed by convention: one global RX FIFO per channel (`channel + 0`), one per-channel Common FIFO index 0 for TX.
- Acceptance filtering is minimal: one “accept all” AFL rule per channel.

Dependencies:
- SocketCAN core including FD/TDC support.
- OF child nodes enumerate enabled channels and optional PHY/transceiver handles.
- Reset controller, clocks, NAPI, shared or split IRQs depending on hardware info.

Integration role:
- `probe()` builds global state, selects SoC descriptor from `of_match`, initializes clocks/resets/IRQs, then registers one CAN netdev per enabled DT child channel.
- `rcar_canfd_global_init()` performs controller-wide reset/config/FIFO/AFL/global interrupt setup and global mode transition.
- `rcar_canfd_channel_probe()` binds per-channel netdev ops, bittiming/TDC constants, NAPI, and optional transceiver.
- RX uses global RX FIFO interrupts plus per-channel NAPI; TX uses common FIFO with echo skb ring depth 8.

Risks:
- Complex mode matrix: `fdmode`, `fd_only_mode`, `shared_can_regs`, and `ch_interface_mode` interact in reset and register-selection paths.
- Acceptance rules are deliberately broad; all filtering is effectively disabled.
- Error handling mixes global and per-channel sources; understanding which interrupts are shared vs split depends on `hw_info`.
- Suspend/resume closes/reopens channels and reinitializes global state; partial failures can leave some channels reopened and others not.
- TX queue accounting depends on `CFSTS_CFMC`; races are mitigated with `tx_lock` but only around part of the producer/consumer state.

Study notes:
- Start with `hw_info` tables and register macros; most control flow branches key off them.
- `rcar_canfd_reset_controller()`, `rcar_canfd_set_bittiming()`, and the IRQ handlers capture the core hardware model.
- This file embeds both controller-global orchestration and per-netdev logic; it is not split by concern.
