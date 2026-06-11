# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_hw_error_regs.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_hw_error_regs.h`
- Purpose: register map for hardware error reporting/status across GT, SoC, and HEC blocks.
- Important symbols: `HEC_UNCORR_ERR_STATUS()`, `ERR_STAT_GT_{COR,NONFATAL,FATAL}`, vector registers, `PVC_COR_ERR_MASK`, `PVC_FAT_ERR_MASK`, and SoC global/local error status helpers.
- Dependencies: relies on `XE_REG`, `_PICK_EVEN`, `REG_BIT`, and an external `HARDWARE_ERROR_CORRECTABLE` enum/value.
- Integration role: lets error-handling code select the right status/vector register based on severity and hardware block.
- Risks: several helpers are parity-based (`_PICK_EVEN`), so wrong caller convention can silently select the wrong MMIO address. Raw constants vs `XE_REG` wrappers are mixed.
- Study notes: group mentally into HEC uncorrectable FW error reporting, GT summary bits, GT vector registers, and SoC master/slave error status.
