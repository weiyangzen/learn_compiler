# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_config.h

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_config.h`
- Purpose: DP-specific constant configuration values for Hibmc hardware programming.
- Important symbols/configuration: bits-per-pixel, symbol-per-clock, MSA constants, reset/clock-enable masks, sync delay macro, and validation/link-rate constants such as `DP_MODE_VALI_CAL`.
- Dependencies/integration: likely consumed by other DP hardware/link code in the same directory; in this subset it serves as a constant table rather than executable logic.
- Risks: constants are hardware-tuned magic numbers with little local derivation; wrong use would silently misprogram timing/training.
- Study notes: treat this as board/IP configuration data and cross-check where each constant feeds hardware setup.
