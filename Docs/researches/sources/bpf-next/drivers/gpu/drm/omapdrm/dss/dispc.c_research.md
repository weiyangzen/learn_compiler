# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dispc.c

Source group: `group-001755-f762838ef100`
Grouped report: `Docs/researches/groups/group-001755-f762838ef100_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dispc.c`
- Purpose: main OMAP DSS DISPC driver implementation. It owns register programming for display managers and overlay planes, SoC feature tables, runtime PM save/restore, IRQ hookup, FIFO/scaler/gamma setup, and platform/component binding.
- Important symbols/configuration:
  - `struct dispc_features` is the core SoC capability table: register field layouts, scaling callbacks, overlay caps, supported pixel formats, FIFO sizing units, and many hardware quirks (`gfx_fifo_workaround`, `has_writeback`, `has_gamma_i734_bug`, etc.).
  - `struct dispc_device` is the live driver state: MMIO base, cached register context, gamma tables, FIFO assignments/sizes, IRQ handler indirection, PM-visible `is_enabled`, and optional `syscon_pol` regmap hook.
  - `mgr_desc[]` maps each manager/channel to IRQ bits, gamma register layout, and per-manager control field descriptors; much manager code is table-driven through `mgr_fld_read/write`.
  - Per-SoC feature tables (`omap24xx_dispc_feats`, `omap44xx_dispc_feats`, `omap54xx_dispc_feats`, etc.) select scaling algorithm, register field widths, supported formats, manager/overlay counts, and quirks.
- Dependencies:
  - Uses `dispc.h` for register addresses/offset calculators and `dispc_coefs.c` via `dispc_ovl_get_scale_coef()`.
  - Relies heavily on DSS/OMAP abstractions from `omapdss.h`/`dss.h`: clock-source lookup, PLL access, manager helpers, debugfs, device ownership, overlay info types.
  - Consumes DRM pixel-format/color metadata (`drm_fourcc.h`, `drm_blend.h`) and Linux PM, regmap, DMA, OF/component infrastructure.
- Integration role:
  - Overlay path: `dispc_ovl_setup()` computes scaling/decimation, address offsets, CSC, rotation, z-order, FIFO thresholds, and writes plane registers.
  - Manager path: `dispc_mgr_*` programs timings, divisors, CPR/transparency/default color, enable/go sequencing, and gamma tables.
  - Lifecycle path: `dispc_bind()` selects feature table from compatible/SoC match, maps registers, initializes gamma/FIFOs, enables runtime PM; suspend/resume save/restore register context and rerun silicon workarounds.
  - ABI/tooling relevance: register programming is encoded explicitly in bitfield writes, so this file is the effective HW programming contract for OMAP DISPC.
- Risks:
  - Many `BUG()` / `BUG_ON()` paths on invalid plane/channel/format assumptions; malformed callers can crash the kernel instead of returning errors.
  - Scaling and rotation logic is highly SoC-specific and uses heuristic/errata-driven limits; changes risk underflow/sync-lost issues rather than obvious failures.
  - Context restore order is critical (`CONTROL`/`IRQENABLE` restored last); subtle reorderings can create spurious IRQs or broken outputs after PM resume.
  - FIFO/gamma errata workarounds mutate hardware state in non-obvious ways, especially the OMAP5 i734 workaround that temporarily drives a fake frame.
- Study notes:
  - Read in layers: feature detection/helpers, context save/restore, overlay setup/scaling path, manager timing/clock path, then bind/PM.
  - The main data-driven design is `dispc->feat` plus `mgr_desc[]`; understanding those tables explains most conditional behavior.
  - The scaling path centers on `dispc_ovl_calc_scaling*()`, `dispc_ovl_set_scaling*()`, and `calc_offset()`, which combine bandwidth, format, rotation, and interlace rules.
