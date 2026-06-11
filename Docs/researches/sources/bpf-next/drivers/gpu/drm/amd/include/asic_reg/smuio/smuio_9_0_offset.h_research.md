# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_9_0_offset.h

Source group: `group-001553-b4c7c7e279a5`
Grouped report: `Docs/researches/groups/group-001553-b4c7c7e279a5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_9_0_offset.h`
- Purpose: register offset map for SMUIO 9.0. It assigns MMIO word offsets and `BASE_IDX` values for the SMUIO block.
- Important symbols/configuration:
  - Declares block base address comment `0x5a000`.
  - ROM access register offsets: `mmROM_CNTL` through `mmROM_SW_DATA_64`.
  - Two extra SVI-related registers at the end: `mmSMUSVI0_PLANE0_CURRENTVID` and `mmSMUSVI0_TEL_PLANE0`.
  - Every symbol has a matching `*_BASE_IDX`, all `0` in this file.
- Dependencies: designed to pair with `smuio_9_0_sh_mask.h`; offsets supply the address, masks supply field layout.
- Integration role: address-level ABI for MMIO accessors in SMU/SMUIO code. The long contiguous `mmROM_SW_DATA_n` range supports indexed software ROM command payload reads/writes.
- Risks:
  - Offsets are relative, not absolute; callers must apply the correct block base/window.
  - Version skew with other SMUIO generations is easy because symbol names are similar while layouts can differ.
  - The SVI registers are appended outside the ROM sequence and could be missed by code that assumes this header is ROM-only.
- Study notes:
  - The ROM software data registers are contiguous from `0x002e` to `0x006d`, which is useful when reviewing loops or burst transfers.
  - `BASE_IDX` staying zero suggests this header does not encode banked instances; any instance selection must happen elsewhere.
