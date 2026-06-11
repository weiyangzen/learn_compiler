# Research: sources/bpf-next/drivers/media/usb/stk1160/stk1160-reg.h

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/stk1160/stk1160-reg.h`
- Purpose: symbolic register map and bit definitions for the STK1160 ASIC.
- Important symbols: GPIO/control blocks (`STK1160_GCTRL`, `STK1160_RMCTL`), strap bits (`STK1160_POSV_L_*`), decimation registers (`STK1160_DMCTRL*` and bitfields), capture window registers (`STK116_CFSPO*`, `STK116_CFEPO*`), serial/I2C registers, PLL/timing registers, and AC97 registers/bits.
- Integration role: shared hardware ABI contract for all STK1160 source files.
- Study notes: decimation and capture-window registers are central to V4L2 format/standard programming; AC97 and strap fields are used for optional audio setup and capability detection.
