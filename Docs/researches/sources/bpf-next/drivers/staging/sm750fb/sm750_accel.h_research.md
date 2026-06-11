# Research: sources/bpf-next/drivers/staging/sm750fb/sm750_accel.h

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/sm750_accel.h`
- Purpose: 2D engine register definitions and accel function prototypes.
- Important symbols/configuration: ROP codes `HW_ROP2_COPY`/`HW_ROP2_XOR`; DE base/data-port address layouts; all DE register offsets and masks (`DE_CONTROL`, `DE_PITCH`, `DE_STRETCH_FORMAT`, etc.); direction macros `TOP_TO_BOTTOM`, `RIGHT_TO_LEFT`; public accel APIs.
- Dependencies: uses `BIT()` and Linux integer types; consumed by `sm750_accel.c` and setup code in `sm750_hw.c`/`sm750.c`.
- Integration role: companion hardware contract for the accel implementation, separate from the broader `ddk750_reg.h`.
- Risks: comments/documentation are partly stale or typoed (`sm750_hm_copyarea`, malformed comment markers in imageblit docs); many operations require byte-to-pixel conversion at call sites, which is easy to misuse.
- Study notes: `DE_CONTROL` is the most important register in this file; nearly every accel op is a different composition of its command and mode bits.
