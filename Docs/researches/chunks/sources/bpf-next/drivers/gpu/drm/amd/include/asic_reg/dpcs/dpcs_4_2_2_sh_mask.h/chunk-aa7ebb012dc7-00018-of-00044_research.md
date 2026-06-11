## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for DPCS 4.2.2. It defines `#define` constants for register field shifts and masks, mostly 16-bit register layouts, using the naming pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

Purpose: provide symbolic bit positions and masks for low-level display PHY/control register programming in the AMD DRM driver. No executable logic appears here; it is ABI/hardware-interface metadata used by C code that reads, writes, or composes MMIO register values.

Important visible register groups:

- `DPCSSYS_CR1_SUPX_ANA_*`: supervisor analog controls for RTUNE, bandgap/reference selection, MPLL A/B analog misc/override/ATB/control/reserved fields.
- `DPCSSYS_CR1_SUPX_DIG_MPLLA_*` and `...MPLLB_*`: digital MPLL power-control override/status/timer/calibration/DAC/SSC fields, mirrored for PLL A and B.
- `DPCSSYS_CR1_SUPX_DIG_ANA_*`: digital-to-analog override/status outputs for MPLL, RTUNE, bandgap, PMIX.
- `DPCSSYS_CR1_LANEX_DIG_ASIC_*`: per-lane ASIC-facing TX/RX override/input/output fields, including request/ack, pstate, rate, width, loopback, polarity, reset, equalization, CDR/VCO load values, and MPHY PWM/termination controls.
- `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_*`: TX power-state and timing controls for P0/P0S/P1/P2, DCC/DAC control, clock alignment, and LBERT.
- `DPCSSYS_CR1_LANEX_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_CDR_*`, `RX_ADPTCTL_*`, `RX_STAT_*`: RX power sequencing, VCO calibration, clock/data recovery, adaptation/equalization, statistics, pattern matching, and status counters.
- The chunk ends mid-definition at `DPCSSYS_CR1_LANEX_DIG_ANA_RX_CAL__RX...`, so later fields are not visible.

Dependencies are implicit: this header is intended to be included by AMDGPU display/DPCS code that also has register address definitions and helper macros for field insertion/extraction. The visible file only supplies masks/shifts; it does not define register addresses, read/write helpers, types, or access ordering.

Integration role: this is part of the hardware register contract between the AMD display driver and DPCS PHY/display-link blocks. Driver code can use these constants to preserve reserved bits, set override enables, poll status fields like `MPLL_LOCK`, `RX_VCO_CAL_DONE`, `ACK`, `VALID`, and program power-up/calibration timings without hard-coded numeric bit math.

Risks and maintenance notes:

- These constants are hardware-version-specific; using them with the wrong ASIC/register block can silently program incorrect bits.
- Many fields are reserved or named `RESERVED`; writes should preserve reserved bits unless hardware documentation explicitly says otherwise.
- A/B MPLL and lane TX/RX groups are highly repetitive but not always identical; avoid assuming symmetry without checking the exact macro.
- Some names appear typo-like but are likely generated from hardware specs, e.g. `tunning`, `fiter`, `ORVD`; changing names would break users.
- Masks are suffixed with `L`; consumers should still use appropriately sized unsigned integer operations when composing values.
- Since this is a partial chunk, do not infer include guards, copyright, register addresses, or later `ANA_RX_CAL` fields from the visible text alone.

Study notes: read this as a hardware bitfield map, not as business logic. Pair each `*_MASK` with its `*_SHIFT`, and look for override-enable fields before assuming a value field takes effect. For display/link bring-up, the key visible themes are MPLL power/lock sequencing, RTUNE calibration, TX/RX lane power states, CDR/VCO calibration, RX adaptation/equalization, and diagnostic/stat counter controls.
