# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_10_0_2_offset.h

Source group: `group-001548-57ce5d65e466`
Grouped report: `Docs/researches/groups/group-001548-57ce5d65e466_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_10_0_2_offset.h`
Purpose: SMUIO 10.0.2 register offset map. It assigns `mm...` register offsets plus `BASE_IDX` selectors for several SMUIO address blocks.

Important symbols/configuration: visible blocks are `smuio_misc` (`mmSMUIO_MCM_CONFIG`, `mmIP_DISCOVERY_VERSION`, scratch registers, pinstrap), `smuio_reset` (`mmSMUIO_MP_RESET_INTR`, `mmSMUIO_SOC_HALT`, `mmSMUIO_GFX_MISC_CNTL`), `smuio_ccxctrl` (golden TSC and PWROK timing registers), `smuio_swtimer` (virtual reset, display timer, IH control), and `smuio_svi0` (telemetry/current VID). The `base address` comments matter because identical small offsets live under different decode blocks.

Dependencies and integration role: meant to pair with a matching shift/mask header so driver code can locate a register here, then apply field masks there. `BASE_IDX` values indicate different register aperture/index spaces and are part of the calling convention for the register access helpers.

Risks: the include guard is incomplete here: `#ifndef _smuio_10_0_2_OFFSET_HEADER` is present but there is no corresponding `#define`, so repeated inclusion is not actually blocked. Also, mixing up base-address comments or `BASE_IDX` values would silently target the wrong register block.

Study notes: treat this as an address catalog, not semantics. Read it alongside the 10.0.2 `sh_mask` file to map offsets to field layout.
