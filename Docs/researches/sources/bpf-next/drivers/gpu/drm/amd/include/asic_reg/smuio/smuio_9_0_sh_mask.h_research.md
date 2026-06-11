# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_9_0_sh_mask.h

Source group: `group-001553-b4c7c7e279a5`
Grouped report: `Docs/researches/groups/group-001553-b4c7c7e279a5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_9_0_sh_mask.h`
- Purpose: bitfield mask/shift header for SMUIO 9.0. It describes how to encode/decode fields inside the offsets defined in the companion 9.0 offset header.
- Important symbols/configuration:
  - ROM block fields: `ROM_CNTL`, `ROM_STATUS`, `CGTT_ROM_CLK_CTRL0`, `ROM_INDEX`, `ROM_DATA`, `ROM_START`, `ROM_SW_CNTL`, `ROM_SW_STATUS`, `ROM_SW_COMMAND`, `ROM_SW_DATA_1..64`.
  - Voltage telemetry fields: `SMUSVI0_PLANE0_CURRENTVID__CURRENT_SVI0_PLANE0_VID` and `SMUSVI0_TEL_PLANE0__SVI0_PLANE0_VDDCOR`.
  - Notable widths: `ROM_INDEX`/`ROM_START` are `0x00FFFFFF`, while `ROM_DATA` and `ROM_SW_DATA_n` are full 32-bit.
  - `ROM_SW_CNTL` encodes `DATA_SIZE`, `COMMAND_SIZE`, and `ROM_SW_RETURN_DATA_ENABLE`.
- Dependencies: paired with `smuio_9_0_offset.h`; intended for use by register helper macros/functions elsewhere.
- Integration role: hardware contract for ROM access sequencing and a small amount of SVI voltage readout. It is the only visible source here describing where the voltage/current VID subfields live.
- Risks:
  - Field definitions are sparse compared with 15.0.8; code needing undocumented fields must rely on other sources.
  - `ROM_SW_CNTL` bit positions differ from the 15.0.8 header, so cross-generation reuse would be unsafe.
  - Only two SVI fields are defined; consumers may over-assume complete SVI coverage.
- Study notes:
  - Best read together with the offset header: ROM command flow is `ROM_SW_COMMAND` + `ROM_SW_CNTL` + `ROM_SW_STATUS` + `ROM_SW_DATA_n`.
  - The SVI macros are isolated at the end, implying they are special additions rather than part of the main ROM register cluster.
