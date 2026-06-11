# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_14_0_2_offset.h

Source group: `group-001551-cbe6d2fae611`
Grouped report: `Docs/researches/groups/group-001551-cbe6d2fae611_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_14_0_2_offset.h`
Purpose: companion register-address header for SMUIO IP version `14_0_2`. It maps symbolic register names to word offsets and `BASE_IDX` selectors, grouped by the same hardware blocks as the mask header: TSC, software timer, misc, I2C, ROM, and GPIO.

Important symbols/configuration: each register is emitted as `regNAME` plus `regNAME_BASE_IDX`. The address-block comments also provide absolute block base addresses such as `0x5a100` for I2C and `0x5a380` for ROM. Large contiguous regions are evident: I2C controller 0 occupies `0x0040-0x006f`, controller 1 mirrors it at `0x0080-0x00af`, ROM software data spans `regROM_SW_DATA_1` through `regROM_SW_DATA_64`, and GPIO/SMIO control spans `0x0140-0x0167`. `BASE_IDX` is mostly `0` or `1`, so callers likely need both offset and index when selecting the right MMIO aperture.

Dependencies/integration role: unlike the mask header, this file provides addressing only. It is meant to pair with a same-version field-definition header and low-level register read/write code. The stable naming alignment with the `13_0_6` mask file shows the intended contract: code references `reg...` for location and `...__FIELD_MASK/SHIFT` for packing.

Risks: the biggest hazard is cross-version mixing. This file is `14_0_2`, while the other provided mask header is `13_0_6`; similar names do not guarantee identical layout. Another risk is assuming offsets are byte offsets rather than register indices; the file does not document access granularity beyond raw hex constants. The long contiguous sequences also make off-by-one mistakes likely when iterating ROM data or mirrored I2C register ranges.

Study notes: treat the block base comments as the top-level map, then memorize a few anchor registers per block: `regSMUIO_MCM_CONFIG`, `regCKSVII2C_IC_CON`, `regCKSVII2C1_IC_CON`, `regROM_CNTL`, `regROM_SW_COMMAND`, `regSMU_GPIOPAD_INT_STAT`. The mirrored I2C layout and monotonically increasing ROM/GPIO offsets are useful for sanity-checking any manual register math.
