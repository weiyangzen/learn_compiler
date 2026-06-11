## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h` (chunk 1/5)

- **Purpose:** Hardware register field-definition header for AMD DCE 11.2 display blocks. It provides compile-time `#define` constants for bit masks and bit shifts, not executable logic. This is the bitfield companion to register-address headers used by low-level DRM/AMDGPU MMIO programming.
- **Important symbols/configuration:** The file follows a strict generated naming scheme:
  - `REGISTER__FIELD_MASK` gives the raw bitmask.
  - `REGISTER__FIELD__SHIFT` gives the field’s bit position.
  - Example families visible here: `PIPE*_PG_*` for pipe power gating, `DCPG_INTERRUPT_*` and `DC_PGFSM_*` for display power-gating control/state, `BL1_PWM_*` and `DC_ABM1_*` for backlight/ABM, `CRTC_*` for timing/interrupt/test-pattern/stereo control, `DAC_*` for analog output, `PERFCOUNTER_*`/`PERFMON_*` for counters, `DCCG_*`/`REFCLK_*`/`DPREFCLK_*` for clocks, `DMIF_*`/`DVMM_*`/`MCIF_*`/`DCI_*` for memory interface and VM/power state, `UNIPHY*` and `UNIPHYLP*` for digital PHY/link/xbar/impcal, `LVTMA_*` for panel power sequencing, and `DC_GPIO_*`/`DC_GPIO_DDC*` for GPIO/DDC pads.
- **Dependencies:** This header is only useful together with matching register offset definitions and register-access helpers elsewhere in the AMD display driver stack. The macros are intended to be consumed by code that packs/unpacks MMIO register values; they do not stand alone.
- **Integration role:** These constants are effectively part of the driver-to-hardware interface contract. Any code that enables clocks, configures timing generators, services interrupts, manages pipe power, sets backlight behavior, programs PHY routing, or inspects status bits depends on these exact encodings matching the ASIC spec.
- **Risks:** 
  - The file is almost certainly generated from hardware documentation; manual edits are high risk.
  - Reserved and debug fields (`*_RESERVED*`, `*_DEBUG*`, `*_TEST_DEBUG*`) should be treated cautiously because misuse can destabilize hardware bring-up or diagnostics.
  - Similar repeated blocks (`PIPE0`..`PIPE7`, `CRTC0`..`CRTC5`, `UNIPHYA`..`UNIPHYG`) invite copy/paste mistakes in consuming code.
  - This chunk is only a partial view and ends mid-definition (`DC_GPIO_DDC2_MASK`), so category coverage is incomplete.
- **Study notes:** Read this file as a hardware taxonomy, not business logic. The fastest way to use it is by grouping registers by subsystem:
  - Power/clock gating: `PIPE*_PG_*`, `DCPG_*`, `DCCG_*`, `DCI_MEM_PWR_*`
  - Scanout/timing: `CRTC_*`
  - Backlight/image adaptation: `BL1_PWM_*`, `DC_ABM1_*`
  - Memory/VM: `DMIF_*`, `DVMM_*`, `MCIF_*`
  - Output PHY/routing: `UNIPHY*`, `DCIO_*`, `LVTMA_*`
  - GPIO/AUX/DDC: `DC_GPIO_*`
  
  For reverse-reading driver code, search for register names first, then use the paired `_MASK`/`_SHIFT` definitions to decode which field is being programmed.
