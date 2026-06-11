# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dispc.h

Source group: `group-001755-f762838ef100`
Grouped report: `Docs/researches/groups/group-001755-f762838ef100_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dispc.h`
- Purpose: register map header for DISPC. It names common registers and computes per-manager/per-overlay register addresses and offsets across OMAP generations.
- Important symbols/configuration:
  - Fixed common register defines such as `DISPC_CONTROL`, `DISPC_CONFIG`, `DISPC_DIVISOR`, gamma-table registers, and MFLAG/global-buffer registers.
  - `struct dispc_coef` defines the packed FIR coefficient layout consumed by scaler programming.
  - Inline address calculators like `DISPC_DEFAULT_COLOR(channel)`, `DISPC_OVL_BASE(plane)`, `DISPC_FIR_COEF_H_OFFSET(plane, i)`, `DISPC_BA0_UV_OFFSET(plane)` encode the per-plane/channel register topology.
- Dependencies:
  - Depends on `enum omap_channel` and `enum omap_plane_id` from included DSS headers.
  - Exported `dispc_ovl_get_scale_coef()` is implemented in `dispc_coefs.c`.
- Integration role:
  - `dispc.c` uses these macros everywhere for MMIO access, register dumps, context save/restore, and feature-specific register selection.
  - This header effectively abstracts the hardware register layout differences so higher-level code can stay mostly table-driven.
- Risks:
  - Many invalid combinations hard-fail with `BUG()`, so callers must not ask for unsupported channel/plane register addresses.
  - Offset definitions are hardware-ABI critical; a wrong constant silently misprograms the engine.
  - Some macros reflect nonuniform layouts across planes, especially UV/scaler/writeback registers; easy place for off-by-generation mistakes.
- Study notes:
  - The file is best read as a register atlas: common block, manager-specific accessors, then overlay base/offset accessors.
  - Compare with `dispc_dump_regs()` and context-save loops in `dispc.c` to see which offsets are actually live on each SoC path.
