# Research: sources/bpf-next/drivers/media/i2c/ccs/smiapp-reg-defs.h

Source group: `group-002133-365bbd7ab1cc`
Grouped report: `Docs/researches/groups/group-002133-365bbd7ab1cc_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/smiapp-reg-defs.h`
Purpose: register map and bitfield catalog for MIPI CCS/SMIA/SMIA++ camera sensors. It is a pure definition header, not executable logic.

Important symbols/configuration: hundreds of `SMIAPP_REG_*` macros encode typed CCI register addresses via `CCI_REG8/16/32`; parameterized macros such as `SMIAPP_REG_U16_FRAME_FORMAT_DESCRIPTOR_2(n)` and `SMIAPP_REG_U8_BINNING_TYPE_n(n)` define indexed register windows; capability/format constants define semantic values for orientation, signalling mode, scaling, binning, pixel order, frame/data format descriptors, and standby/reset behavior.

Dependencies: `<media/v4l2-cci.h>` supplies the `CCI_REG*` helpers and `CCS_FL_FLOAT_IREAL`; `<linux/bits.h>` supplies `BIT()` for bit masks.

Integration role: shared ABI-style contract between sensor drivers and generic CCS/SMIA handling code. The typed register macros matter because later code can distinguish 8/16/32-bit transactions and special float-encoded registers.

Risks: bounds on indexed macros are only comments, not enforced; consumers must honor them. The file mixes raw numeric enums with bit masks, so misuse is easy if caller code does not track register width and encoding.

Study notes: the file is easiest to read by grouping registers into identity, format discovery, streaming control, timing/crop/scale, transport, correction/ISP, actuator/flash, and capability blocks.
