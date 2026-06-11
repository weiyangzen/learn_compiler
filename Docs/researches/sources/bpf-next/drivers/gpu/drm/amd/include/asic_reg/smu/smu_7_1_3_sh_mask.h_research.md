# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h/chunk-e2a6f2239268-00001-of-00002_research.md` |
| 2 | 262144-351110 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h/chunk-e2a6f2239268-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e2a6f2239268-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h`

This chunk is the start of an AMDGPU SMU 7.1.3 register bitfield header. It contains only preprocessor constants: each visible hardware register field is represented as a `*_MASK` plus matching `*__SHIFT` macro. There are no functions, structs, includes, or executable logic in the visible portion.

Important configuration and symbols:
- Include guard: `SMU_7_1_3_SH_MASK_H`.
- Indirect SMU access fields: `GCK_SMC_IND_INDEX`, `SMC_IND_INDEX[_0..7]`, `SMU_IND_INDEX[_0..7]`, `SMU_SMC_IND_INDEX`, with full-width address/data masks.
- Clock and PLL controls: `CG_DCLK_CNTL`, `CG_VCLK_CNTL`, `CG_ECLK_CNTL`, `CG_ACLK_CNTL`, `CG_MCLK_CNTL`, `GCK_DFS_BYPASS_CNTL`, `CG_SPLL_FUNC_CNTL[_2..7]`, `SPLL_CNTL_MODE`, spread-spectrum fields.
- Fuse and strap fields: `GCK_MCLK_FUSES`, `CC_RCU_FUSES`, `CC_SMU_MISC_FUSES`, `CC_SCLK_VID_FUSES`, `CC_HARVEST_FUSES`, `PM_FUSES_*`, `CC_THM_STRAPS0`.
- Reset/security/control surfaces: `RCU_UC_EVENTS`, `RCU_MISC_CTRL`, `RCU_VIRT_RESET_REQ`, `SMU_STATUS`, `SMU_FIRMWARE`, `SMU_INPUT_DATA`.
- GPIO and interrupt fields: `GPIOPAD_*`, including pinstraps, interrupt enable/status/ack/type/polarity, pull-up/down, receiver selection.
- Firmware/PM tables: large flattened macro families `MCARB_DRAM_TIMING_TABLE_*`, `DPM_TABLE_*`, `SOFT_REGISTERS_TABLE_*`, and `SMU_PM_STATUS_0..127`.
- Thermal/fan monitoring/control: `CG_THERMAL_*`, `CG_MULT_THERMAL_*`, `THM_TMON*`, `CG_FDO_CTRL*`, `CG_TACH_*`.

Dependencies are implicit rather than textual: this chunk has no `#include`s and defines no helper macros. Consumers must already know the register addresses and use these mask/shift constants with MMIO or firmware-table access helpers elsewhere. The file’s role is ABI-like hardware description: it encodes register layouts and packed SMU table fields for AMD GPU power, clock, thermal, fuse, and firmware-management paths.

Risks:
- Any incorrect mask or shift directly changes hardware bit interpretation.
- The macros live in the global preprocessor namespace and are highly collision-prone.
- Many fields are full-width `0xffffffff`; callers must avoid shifting or narrowing mistakes.
- Reserved/padding fields are explicitly exposed, so writers need to preserve unknown bits where required.
- This is chunk 1 of 2 and ends mid-definition at `GENERAL_PWRMG`, so the visible file is incomplete.

Study notes:
- Treat each macro pair as a packed-field contract: extract with `(value & MASK) >> SHIFT`, insert by clearing `MASK` then OR-ing shifted data.
- The `DPM_TABLE_*` and `SOFT_REGISTERS_TABLE_*` ranges are especially relevant to firmware-facing binary layout, not ordinary C data modeling.
- Repetition across numbered levels suggests fixed-size tables for graphics, memory, UVD, VCE, ACP, SAMU, PCIe link, and PM status entries.

### Chunk 2: `chunk-e2a6f2239268-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h`

This chunk is a generated-style AMD SMU 7.1.3 register bitfield mask header. It exposes C preprocessor constants for register fields as paired `*_MASK` and `*__SHIFT` macros, intended for low-level driver code that reads, writes, packs, or decodes MMIO/SMU register values.

Important symbol groups visible here include power management controls such as `GENERAL_PWRMGT__*`, `CNB_PWRMGT_CNTL__*`, `SCLK_PWRMGT_CNTL__*`, profile tracking via `TARGET_AND_CURRENT_PROFILE_INDEX__*` and `_1__*`, clock/frequency voting via `CG_FREQ_TRAN_VOTING_0` through `_7`, deep sleep controls via `SCLK_DEEP_SLEEP_CNTL*` and `LCLK_DEEP_SLEEP_CNTL*`, AVFS controls/status via `PWR_AVFS_*`, display timers via `PWR_DISP_TIMER*`, VDDGFX idle fields, LCAC/CAC counters and overrides, ROM/SMC indirect access fields, and final status fields such as `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK`, `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK`, and `PWR_SVI2_STATUS__PLANE*_VID`.

There are no functions, types, includes, or runtime logic in this visible chunk. Its dependency direction is outward: other AMDGPU/SMU code depends on these definitions to avoid hard-coded bit constants. The file itself depends only on the C preprocessor and ends with `#endif /* SMU_7_1_3_SH_MASK_H */`, indicating an include guard exists earlier outside this chunk.

The integration role is ABI/hardware-interface relevant: these masks define the exact bit layout expected by SMU/GPU hardware registers. Many fields are full-register masks like `0xffffffff`, while others define packed subfields and single-bit enables/status flags. Repeated numbered groups are significant: `CG_FREQ_TRAN_VOTING_0..7`, `PWR_AVFS0..27_CNTL_STATUS`, `LCAC_MC0..7`, `ROM_SW_DATA_1..64`, and `GC_CAC_ACC_CU0..15` imply indexed hardware blocks or register banks.

Risks are mostly maintenance and correctness risks. Any wrong mask or shift can silently corrupt hardware register programming. Names with doubled `MASK_MASK`, such as `SCLK_DEEP_SLEEP_CNTL__SMU_BUSY_MASK_MASK`, appear intentional given the field name likely ends in `_MASK`, but they are easy to misuse or “clean up” incorrectly. The chunk begins mid-definition (`T__STATIC_PM_EN_MASK 0x2`), so earlier context is unavailable and should not be reconstructed from this chunk alone.

Study notes: treat this as declarative hardware metadata, not hand-authored algorithmic code. When using these constants, pair each `*_MASK` with its matching `*__SHIFT`, preserve reserved/spare fields, and avoid assuming numbered register groups are interchangeable unless surrounding driver code or hardware docs say so.
