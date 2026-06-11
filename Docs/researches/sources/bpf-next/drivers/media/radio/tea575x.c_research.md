# Research: sources/bpf-next/drivers/media/radio/tea575x.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/radio/tea575x.c`
- Purpose: common low-level/V4L2 support for TEA5757/5759 AM/FM tuner chips used by multiple board drivers.
- Important symbols: TEA575x bitfield macros, `bands[]`, low-level I/O (`snd_tea575x_write/read`), frequency conversion helpers, hw seek, and public init/exit APIs.
- Dependencies: board-provided `struct snd_tea575x` ops from `media/drv-intf/tea575x.h`, V4L2 video/control APIs, and raw I/O timing (`udelay`, `schedule_timeout_interruptible`).
- Integration role: acts as a reusable library-style driver layer; board-specific drivers provide pin toggling and metadata, then call exported init/set/seek helpers.
- Risks: timing-sensitive bit-banging and readback assumptions can fail on marginal hardware; seek logic depends on readable hardware state and explicitly disables `VIDIOC_S_HW_FREQ_SEEK` when unavailable.
- Study notes: the code supports FM, Japanese FM, and AM through band-specific crystal-offset math; mute is implemented by rewriting the tuner word rather than a separate audio path.
