# Research: sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-timestamp.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-timestamp.c`
Purpose: Maintains a hardware timestamp counter as a Linux `timecounter` and stamps RX/TX/error skbs.

Important symbols/configuration:
- `rkcanfd_timestamp_init()` programs the hardware prescaler and computes cyclecounter mult/shift.
- `rkcanfd_timestamp_work()` periodically reads the timecounter to avoid missing 32-bit wraparound.
- `rkcanfd_skb_set_timestamp()` converts raw controller timestamps into `skb_shared_hwtstamps`.

Dependencies:
- Linux `cyclecounter`/`timecounter`, delayed work, `ktime_get_real_ns()`.

Integration role:
- Started/stopped with controller lifecycle in core.
- Used by RX/TX/error paths for hardware timestamp propagation.

Risks:
- Poll interval derives from clock and bitrate assumptions; incorrect divider/rate assumptions would degrade timestamp continuity.
- Timestamp domain is real time (`ktime_get_real_ns`), not monotonic.

Study notes:
- This is infrastructure, but it is essential to understand why IRQ and RX paths pass raw `u32` timestamps around.
