# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-regdefine.h

Source group: `group-002184-25787b159447`
Grouped report: `Docs/researches/groups/group-002184-25787b159447_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-regdefine.h`
- Purpose: central register and command/query definition header for the Wave5 firmware ABI.
- Important symbols: `enum W5_VPU_COMMAND`, `enum query_opt`, global registers like `W5_VPU_BUSY_STATUS`, command mailboxes such as `W5_CMD_*`, decoder/encoder result registers `W5_RET_*`, and backbone/GDI bus-control offsets.
- Dependencies/config: macro-only ABI header consumed by `wave5-hw.c` and `wave5-vdi.c`; relies on Linux `BIT()`/`GENMASK()`/register-style arithmetic.
- Integration role: encodes the contract between host driver and Wave5 firmware. Comments document many bit layouts and command-phase reinterpretations of the same addresses.
- Risks: many addresses intentionally alias across commands and between decoder/encoder flows. Misreading a register outside the proper command/query context will produce valid-looking but wrong data.
- Study notes: the comments are unusually valuable here; they explain field packing for remap, reset, decoder picture type, and result/query semantics that the C code later decodes.
