# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_8_sh_mask.h

Source group: `group-001553-b4c7c7e279a5`
Grouped report: `Docs/researches/groups/group-001553-b4c7c7e279a5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_8_sh_mask.h`
- Purpose: generated bitfield definition header for SMUIO 15.0.8 registers. It provides `__SHIFT` and `__MASK` macros for programming or decoding SMUIO register values without embedding literals in driver code.
- Important symbols/configuration:
  - TSC/power sequencing: `PWROK_REFCLK_GAP_CYCLES`, `GOLDEN_TSC_*`, `SOC_GOLDEN_TSC_SHADOW_*`, `SOC_GAP_PWROK`.
  - Power/display timer and interrupt handling: `PWR_DISP_TIMER_CONTROL`, `PWR_DISP_TIMER2_CONTROL`, `PWR_DISP_TIMER_GLOBAL_CONTROL`, `PWR_IH_CONTROL`, `PWR_VIRT_RESET_REQ`.
  - Misc topology/strap state: `SMUIO_MCM_CONFIG`, `IP_DISCOVERY_VERSION`, `SCRATCH_REGISTER0..7`.
  - Two DesignWare-style I2C blocks: `CKSVII2C_*` and mirrored `CKSVII2C1_*`, including control, target/slave address, FIFO thresholds, interrupt status/mask, enable/status, timing, and component parameter/version/type registers.
  - ROM/SPI flash access: `ROM_CNTL`, `PAGE_MIRROR_CNTL`, `ROM_STATUS`, `ROM_INDEX`, `ROM_DATA`, `ROM_SW_*`.
  - GPIO/padmux/interrupt fabric: `SMU_GPIOPAD_*`, `SMUIO_GPIO_INT[0-3]_SELECT`, `SMIO_*`, `OPEN_DRAIN_SELECT`.
- Dependencies: meant to be paired with matching register offset headers for SMUIO 15.x so code can combine an MMIO address macro with these field masks/shifts. The repeated naming pattern suggests machine-generated ASIC register metadata.
- Integration role: low-level ABI surface between AMDGPU SMU/SMUIO code and hardware. These macros are the canonical layout contract for composing MMIO writes and extracting fields from MMIO reads.
- Risks:
  - Very version-specific; using these masks with another SMUIO revision would silently corrupt field programming.
  - Some registers only expose comments or shifts, with no masks shown for all fields; callers must know when full-width access is intended.
  - Large duplicated I2C/I2C1 blocks increase copy/paste error risk when writing call sites.
  - Several one-bit enables/resets (`*_clk_gate_en`, `*_reset_en`, interrupt ack bits) are easy to misuse if write-1-to-clear/write-1-to-trigger semantics are assumed incorrectly elsewhere.
- Study notes:
  - Read in functional clusters rather than top-to-bottom: TSC, timers, misc, I2C, ROM, GPIO.
  - The `CKSVII2C_*` layout closely resembles Synopsys DW_apb_i2c register conventions, which helps interpret `*_INTR_STAT`, `*_CLR_*`, and `*_COMP_*`.
  - `ROM_SW_DATA_1..64` indicates a wide software-command data window for ROM/SPI transactions.
