# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_14_0_2_sh_mask.h

Source group: `group-001552-a9fe1b1e3f7e`
Grouped report: `Docs/researches/groups/group-001552-a9fe1b1e3f7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_14_0_2_sh_mask.h`
This header is a pure register-field definition table for SMUIO 14.0.2. It exposes `__SHIFT` and `__MASK` macros for multiple SMUIO address blocks: TSC, software timers, misc, I2C/I2C1, ROM, and GPIO. There is no executable logic; its value is in giving callers exact bit layouts for MMIO register packing/unpacking.

Important symbols are grouped by hardware block. TSC fields cover `PWROK_REFCLK_GAP_CYCLES`, `GOLDEN_TSC_*`, and `SOC_GAP_PWROK`. Software-timer fields define interrupt count/enable/status bits for `PWR_DISP_TIMER*` plus `PWR_IH_CONTROL`. The I2C blocks are extensive and duplicated for `CKSVII2C_*` and `CKSVII2C1_*`, covering controller mode, FIFO thresholds, interrupt state/masks, abort/enable/status, and component capability registers. ROM fields cover flash/ROM access control (`ROM_CNTL`, `ROM_SW_*`, `PAGE_MIRROR_CNTL`). GPIO fields define wide bitmap-style control and interrupt registers such as `SMU_GPIOPAD_*`, `SMUIO_GPIO_INT*`, and `SMIO_*`.

Dependencies are structural rather than textual: these macros only become useful when paired with register offset definitions and MMIO helpers elsewhere in the driver. The naming convention is consistent: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which is typical for generated AMD ASIC headers.

Integration role: this file is effectively part of the hardware ABI between the AMD DRM driver and SMUIO register blocks. Any code touching SMUIO I2C, ROM, GPIO straps, or timing state will rely on these constants to avoid hardcoded magic numbers.

Risks are mostly maintenance and correctness risks. The file is large and clearly generated, so accidental manual edits are risky. Version skew is critical: many fields are family-specific, and reusing these masks against another SMUIO revision would silently misdecode bits. Some registers in comments have no visible masks here, which means consumers may need raw register semantics from other documentation or companion headers.

Study notes: start by learning the block boundaries from the `addressBlock` comments. The two I2C controllers are near-mirrors with `1`-suffixed symbol names. ROM software access uses a command/status/data-window pattern with `ROM_SW_DATA_1` through `ROM_SW_DATA_64`. GPIO registers are mostly bitmaps over many pads, so reads/writes are likely bulk bit operations rather than per-pin structs.
