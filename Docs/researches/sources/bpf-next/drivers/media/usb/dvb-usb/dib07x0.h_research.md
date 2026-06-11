# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dib07x0.h

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dib07x0.h`
- Purpose: tiny GPIO numbering header for DiB07x0-family USB bridges.
- Important symbols: `enum dib07x0_gpios` maps logical GPIO names to non-contiguous hardware indices (`GPIO0=0`, `GPIO10=15`); `GPIO_IN` and `GPIO_OUT` define direction flags.
- Dependencies: meant for bridge/device code that calls GPIO helpers such as `dib0700_set_gpio`.
- Integration role: centralizes board files’ GPIO naming so attach/reset code can use symbolic pins instead of raw indices.
- Risks: values are hardware-specific and sparse; using numeric assumptions instead of these enums would break board sequencing.
- Study notes: this file is purely ABI-ish constant definition; keep it nearby when decoding GPIO-heavy attach routines.
