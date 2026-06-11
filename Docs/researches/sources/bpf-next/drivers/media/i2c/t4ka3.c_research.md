# Research: sources/bpf-next/drivers/media/i2c/t4ka3.c

Source group: `group-002150-7960fb47cc5b`
Grouped report: `Docs/researches/groups/group-002150-7960fb47cc5b_research.md`

## `sources/bpf-next/drivers/media/i2c/t4ka3.c`
Purpose: Modern V4L2 sensor driver for the Toshiba T4KA3 8 MP CSI-2 camera. It supports crop/format negotiation, 1x/2x binning-derived modes, basic image controls, runtime PM, and stream setup via CCI regmap.

Important symbols/configuration: Geometry constants define native/active array sizes, timing, and fixed pixel rate/link frequency assumptions. `struct t4ka3_data` holds the subdev, single source pad, controls, current mode window/binning, GPIOs, regmap, and lane info. `t4ka3_init_config`, `t4ka3_pre_mode_set_regs`, and `t4ka3_post_mode_set_regs` are the startup/mode scripts. `t4ka3_calc_mode()` chooses binning and centered post-binning window placement from active crop + requested format. `t4ka3_set_pad_format()` updates active mode bookkeeping and dynamically adjusts `vblank`/`hblank` control ranges. `t4ka3_enable_stream()` powers up, writes init scripts, enables param hold, applies mode registers, restores controls, releases hold, and starts streaming.

Dependencies/integration: Uses CCI regmap, V4L2 async sensor registration, subdev active-state crop/format APIs, runtime PM, GPIO-based powerdown/reset, ACPI matching, and V4L2 control framework. It is a single-source-pad RAW10 Bayer CSI-2 sensor.

Risks/study notes: Several comments note missing datasheet knowledge and inferred behavior: pixel rate/link frequency are approximations, some registers are “unknown”, and output height is written as `fmt->height - 2` due to observed hardware behavior. `T4KA3_REG_DIGGAIN_*` are defined but unused, so only analogue gain is currently exposed. The new copyright line shows 2026 maintenance activity, but the driver still carries reverse-engineering-style caveats; study it as a pragmatic sensor driver built from observed behavior rather than complete vendor documentation.
