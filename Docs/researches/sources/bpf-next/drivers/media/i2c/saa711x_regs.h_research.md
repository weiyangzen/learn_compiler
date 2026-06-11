# Research: sources/bpf-next/drivers/media/i2c/saa711x_regs.h

Source group: `group-002150-7960fb47cc5b`
Grouped report: `Docs/researches/groups/group-002150-7960fb47cc5b_research.md`

## `sources/bpf-next/drivers/media/i2c/saa711x_regs.h`
Purpose: Central register and bitfield header for the SAA711x family. It gives symbolic names for decoder, audio clock, VBI slicer, scaler, and PLL registers plus a few SAA7113-specific masks.

Important symbols/configuration: Register defines cover the whole address space used by `saa7115.c`, from frontend decoder registers (`R_02_INPUT_CNTL_1`) through scaler tasks A/B (`R_90_*`, `R_C0_*`) and PLL/pulse generator (`R_F0_*`). The SAA7113 mask/offset macros (`SAA7113_R_08_*`, `SAA7113_R_10_*`, `SAA7113_R_12_*`, `SAA7113_R_13_*`) support platform-data overrides. The large `#if 0` block is documentation/debug scaffolding, not compiled code.

Dependencies/integration: Consumed almost entirely by `saa7115.c`; the naming scheme makes the driver’s register tables and scaler code readable.

Risks/study notes: This header is ABI-relevant only inside the driver source tree, but it is the canonical mapping for magic register numbers in the family. The disabled descriptor table is useful as human reference when auditing register writes.
