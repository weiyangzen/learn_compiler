# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_3_offset.h

Source group: `group-001550-5f3c3048165c`
Grouped report: `Docs/researches/groups/group-001550-5f3c3048165c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_3_offset.h`

This header provides register offsets and base-index selectors for SMUIO IP `13.0.3`. Unlike the `13.0.2` mask file, it is a narrower surface: reset (`SMUIO_MP_RESET_INTR`, `SMUIO_SOC_HALT`), TSC/PWROK timing, software timers/interrupt control, misc discovery and scratch registers, and GPIO/SMIO registers. It does not expose I2C or ROM register offsets in this versioned file subset.

Important symbols are the `reg*` names plus matching `*_BASE_IDX` constants. The `addressBlock` comments and `base address` markers show the logical MMIO partitioning, while `BASE_IDX` values indicate which register aperture/table a consumer must use. Notable blocks are `aid_smuio_smuio_tsc_SmuSmuioDec` for TSC shadow/increment state, `aid_smuio_smuio_swtimer_SmuSmuioDec` for `PWR_DISP_TIMER*` and `PWR_IH_CONTROL`, and `aid_smuio_smuio_gpio_SmuSmuioDec` for GPIO interrupt routing and SMIO programming.

Its main dependency is the matching `smuio_13_0_3_sh_mask.h`; offsets alone are insufficient to form read/modify/write operations. Integration role: this is the address map consumed by low-level SMUIO/GPIO/power-management code. Risks are mostly structural: `BASE_IDX` values differ from other SMUIO versions, so reusing tables across versions will address the wrong aperture; the visible subset is incomplete relative to older versions, so consumers must not assume I2C/ROM availability from this file alone. Study notes: compare this file first when auditing version-to-version register moves, because it tells you which blocks remained exposed in `13.0.3`.
