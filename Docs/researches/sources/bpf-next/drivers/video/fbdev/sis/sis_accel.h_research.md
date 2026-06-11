# Research: sources/bpf-next/drivers/video/fbdev/sis/sis_accel.h

Source group: `group-003500-74ad07814b7c`
Grouped report: `Docs/researches/groups/group-003500-74ad07814b7c_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/sis_accel.h`
- Purpose: low-level accelerator command/register definitions and submission macros for SiS 300 and 315-family 2D engines.
- Important symbols: optional locking wrappers (`CRITBEGIN/END`), engine command bits (`BITBLT`, `TRANSPARENT_BITBLT`, `PATFG`, `SRCSYSTEM`, `X_INC`, `CLIPENABLE`), MMIO register offsets (`SRC_ADDR`, `DST_PITCH`, `COMMAND_READY`, `FIRE_TRIGGER`), queue status registers (`Q_STATUS`, `BR(16)`), and large macro families `SiS300*` / `SiS310*` for writing command parameters.
- Dependencies: requires an in-scope `ivideo` and `CmdQueLen` alias, plus MMIO access macros from `sis.h`. The macros are tightly coupled to `struct sis_video_info` fields such as `mmio_vbase`, `cmdqueuelength`, and `CommandReg`.
- Integration role: this header is the hardware-facing layer used by `sis_accel.c` to build and fire 2D commands without function-call overhead.
- ABI/binary-tooling relevance: register offsets and queue semantics encode the MMIO protocol for the SiS engines; comments document the meaning of queue/idle bits and register packing.
- Risks: macro API is stateful and side-effect heavy; callers must sequence `Setup*`, `SetupROP`, `SetupCMDFlag`, and `DoCMD` correctly; idle detection uses repeated busy loops with no timeout, so broken hardware can hang the caller.
- Study notes: the 300 and 315 engines use similar concepts but different register maps and queue semantics; understanding the distinction is necessary before modifying shared acceleration code.
