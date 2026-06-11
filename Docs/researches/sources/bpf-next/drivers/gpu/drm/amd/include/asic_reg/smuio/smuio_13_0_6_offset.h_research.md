# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_6_offset.h

Source group: `group-001550-5f3c3048165c`
Grouped report: `Docs/researches/groups/group-001550-5f3c3048165c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_6_offset.h`

This header is a broader register offset map for SMUIO IP `13.0.6`. It includes reset, TSC, software timers, misc discovery/scratch, both I2C controllers, ROM/SPI flash access, GPIO/SMIO, and `SMUIO_PWRMGT`. Compared with `13.0.3_offset.h`, it reintroduces substantial peripheral coverage.

Important symbols/configuration are the dense `regCKSVII2C_*` and `regCKSVII2C1_*` ranges, `regROM_*`/`regROM_SW_DATA_1..64`, and `regSMUIO_PWRMGT`. The address-block comments show a classic split between reset, timing, I2C, ROM, and GPIO domains. `BASE_IDX` is also version-specific here: most SMUIO-local blocks use index `0`, while TSC/misc scratch regions use `1`, differing from `13.0.3`.

Dependencies are the same pattern as other generated register headers: consumers need matching field definitions for safe bit manipulation, plus MMIO access infrastructure outside this snippet. Integration role: this file is the address inventory for low-level firmware-facing driver code that touches board straps, GPIO interrupts, SMIO voltage IDs, I2C buses, or ROM transport. Risks are high for copy/paste across versions because the offset names overlap heavily while `BASE_IDX` assignments differ; the long sequential `ROM_SW_DATA_*` bank is also easy to index incorrectly in manual code. Study notes: this file is best read as a capability map for `13.0.6` because it shows which SMUIO sub-blocks are actually surfaced to software in this IP revision.
