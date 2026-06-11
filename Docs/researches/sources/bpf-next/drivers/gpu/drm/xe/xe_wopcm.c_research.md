# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_wopcm.c

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wopcm.c`
- Purpose: computes and programs WOPCM (Write Once Protected Content Memory) partitioning for GuC/HuC firmware and reserved hardware context space.
- Important symbols: size constants (`DGFX_WOPCM_SIZE`, `MTL_WOPCM_SIZE`, `WOPCM_RESERVED_SIZE`, `GUC_WOPCM_RESERVED`, `WOPCM_HW_CTX_RESERVED`); `__check_layout()` validates GuC/HuC fit; `__wopcm_regs_locked()` detects BIOS-preprogrammed locked layout; `__wopcm_init_regs()` writes `GUC_WOPCM_SIZE` and `DMA_GUC_WOPCM_OFFSET`; `xe_wopcm_init()` is the main entry.
- Dependencies: GT/MMIO register definitions from `regs/xe_guc_regs.h`, forcewake assertions, firmware size queries from `xe_uc_fw_*`, DRM logging, and platform info in `xe_device`.
- Integration role: runs before uC firmware upload; partitions total WOPCM, optionally respects prelocked BIOS values, and persists chosen GuC base/size into `struct xe_wopcm`.
- Risks: hardcoded platform sizes are marked `FIXME`; `max_wopcm_size()` is explicitly noted as giving overall maximum, not per-GT size; programming is write-once/locked hardware state, so miscalculation is costly; locked-register path trusts firmware sizes against a coarser max-size check.
- Study notes: layout math is conservative and alignment-sensitive. The function requires GuC FW size to be nonzero and forcewake held; error injection is enabled for probe-path testing via `ALLOW_ERROR_INJECTION`.
