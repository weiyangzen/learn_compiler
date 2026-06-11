# Research: sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_reg.h

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_reg.h`
Purpose: register map and bitfield definitions for the Sun6i ISP block.

- Important symbols: `SUN6I_ISP_ADDR_VALUE(a)` converts byte addresses to word-addressed form; grouped register definitions cover frontend (`FE_*`), SRAM, module enables, input mode/format, auto-exposure, optical black, denoise, Bayer/WB, channel sizing/scaling, and output buffer addresses.
- Dependencies: Linux bit helpers from `<linux/kernel.h>` (`BIT`, `GENMASK`).
- Integration role: all low-level programming of the ISP hardware should be expressed through these macros rather than open-coded constants; it is effectively the hardware ABI description for the driver.
- Risks: many macros silently mask/truncate input values; callers must already validate widths/heights/strides/enum values. Comments note SoC-specific registers like `SUN6I_ISP_FE_INT_LINE_NUM_REG`, so reuse across variants can be error-prone.
- Study notes: the visible feature surface suggests a fairly complete ISP pipeline, but only a subset may actually be driven by current code.
