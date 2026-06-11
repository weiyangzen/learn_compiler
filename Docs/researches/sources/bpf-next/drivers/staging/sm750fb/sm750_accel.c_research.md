# Research: sources/bpf-next/drivers/staging/sm750fb/sm750_accel.c

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/sm750_accel.c`
- Purpose: implementation of 2D acceleration primitives against the DE/DPR register interface.
- Important symbols/configuration: low-level MMIO helpers `write_dpr`, `read_dpr`, `write_dp_port`; setup `sm750_hw_de_init`; format programming `sm750_hw_set2dformat`; drawing ops `sm750_hw_fillrect`, `sm750_hw_copyarea`, `sm750_hw_imageblit`; transparency preservation via `de_get_transparency`.
- Dependencies: register definitions from `sm750_accel.h`; function pointers and MMIO bases from `struct lynx_accel`; `de_wait()` callback provided by `sm750_hw.c`.
- Integration role: backing implementation for fbdev accelerated ops in `sm750.c`.
- Risks: host blit path casts arbitrary source pointers to `unsigned int *`, which assumes alignment and native endianness; no explicit barriers beyond `writel`; `sm750_hw_copyarea()` waits after programming base/pitch/window but before source/dest/dimension, so ordering is subtle; unsupported image depths fall back in caller, not here.
- Study notes: copy direction handling is the key correctness logic; follow overlap cases before reading the register writes.
