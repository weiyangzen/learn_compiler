# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_7_0_offset.h

Source group: `group-001559-e3d633dca0ae`
Grouped report: `Docs/researches/groups/group-001559-e3d633dca0ae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_7_0_offset.h`
Purpose: register offset map for UVD 7.0, organized by hardware address block and base address. Unlike `uvd_6_0_d.h`, this file explicitly annotates block structure and per-register base index metadata.

Important symbols/configuration:
- Address-block layout:
  - `uvd0_uvd_pg_dec` at base `0x1fb00`
  - `uvd0_uvdnpdec` at base `0x20000`
  - `uvd0_uvddec` at base `0x20c00`
- Each register has an offset plus `*_BASE_IDX`, e.g. `mmUVD_POWER_STATUS` / `mmUVD_POWER_STATUS_BASE_IDX`.
- Notable additions/changes visible here: DPG-prefixed ring/cache registers (`mmUVD_DPG_*`), JRBC registers (`mmUVD_JRBC_*`), `mmJPEG_CGC_*`, `mmUVD_FW_STATUS`, `mmUVD_LMI_VM_CTRL`, `mmUVD_CONTEXT_ID2`.

Dependencies:
- Offset-only header; requires separate mask/enum definitions elsewhere for field interpretation.
- Consumed by code that understands block base addressing plus `BASE_IDX`.

Integration role:
- Encodes the spatial organization of UVD 7.0 hardware, which matters for block-based register access and power-gated sub-block programming.
- The DPG/JRBC/JPEG entries suggest broader partitioning of decode, firmware, and JPEG control paths at this generation.

Risks:
- Offsets are relative to documented block bases, so callers must combine them correctly; misuse of block/base addressing can target the wrong register space.
- `BASE_IDX` metadata adds another axis of addressing state beyond the raw offset.
- This file is only an offset map; using it without the matching masks would force error-prone literal bit manipulation.

Study notes:
- Start from the block comments; they are the most informative part of the file.
- Compare this file’s grouped structure with the flatter 6.0 address header to understand visible generational changes in register organization.
