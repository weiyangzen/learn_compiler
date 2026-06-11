# Research: sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd.h

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd.h`
Purpose: Shared register definitions, quirk documentation, private structs, inline MMIO helpers, and internal APIs for the Rockchip CAN-FD driver.

Important symbols/configuration:
- Exhaustive register/bitfield definitions for classic and FD paths.
- Quirk flags `RKCANFD_QUIRK_*` with detailed comments documenting hardware errata and intended workarounds.
- `struct rkcanfd_priv` carries CAN core state, RX offload, timestamps, corrected error counters, clock/reset handles, and custom stats.
- TX ring depth is fixed at 2 (`RKCANFD_TXFIFO_DEPTH`).

Dependencies:
- CAN core, CAN RX offload, timecounter, reset/clk APIs, u64 stats.

Integration role:
- Defines the interface among the split compilation units.
- Encodes most driver invariants, especially around errata behavior and queue accounting.

Risks:
- One visible register definition looks suspicious: `RKCANFD_REG_FD_RXDATA6` duplicates offset `0x320`, which matches `RXDATA5`; if not intentional, that is an ABI bug in register map constants.
- Quirk comments describe known broken CAN-FD reception conditions; supported feature bits in core must be read alongside these caveats.

Study notes:
- This header is unusually important because the errata comments explain why later code is structured the way it is.
