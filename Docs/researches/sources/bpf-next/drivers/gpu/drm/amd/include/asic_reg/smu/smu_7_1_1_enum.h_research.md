# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_enum.h

Source group: `group-001544-2d8d8ccb27da`
Grouped report: `Docs/researches/groups/group-001544-2d8d8ccb27da_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_enum.h`
Purpose: value-definition header for SMU 7.1.1-era hardware constants and enums. It encodes firmware message IDs, version constants, debug block IDs, tiling/addressing modes, cache/memory policies, and pixel/surface formats.

Important symbols/configuration:
- Firmware/message constants: `SMC_MSG_*`, `SMC_VERSION_MAJOR/MINOR`, `SMC_HEADER_SIZE`, `ROM_SIGNATURE`. These define host-to-SMC command IDs and basic firmware metadata expectations.
- Address-space sizing constants: `CG_SRBM_*`, `RCU_*`, `SFP_*`, `*_KEY_*`; these look like ROM/image layout or microcontroller memory-map constants.
- Debug topology enums: `DebugBlockId`, `DebugBlockId_OLD`, `DebugBlockId_BY2/BY4/BY8/BY16`. These provide several naming/compression schemes for hardware debug/perf blocks.
- Surface/addressing enums: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `RowTiling`, `PipeConfig`, `NumBanks`, `BankWidth`, `MacroTileAspect`, `MicroTileMode`, `TileSplit`, `SampleSplit`.
- Format enums: `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, `IMG_NUM_FORMAT`, plus depth/stencil/export enums.
- Cache/perf/policy enums: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`.

Dependencies:
- Standalone C header using `typedef enum`; no external includes required.
- Meant to pair with register headers and bitfield definitions so driver code can populate register fields, firmware messages, and command tables with symbolic values.

Integration role:
- Supplies the semantic layer above raw registers: the driver can write a register from `smu_7_1_1_d.h` and choose field values from this file.
- The mix of graphics surface/tile enums and SMU/debug constants suggests this header is reused across power, debug, and memory/surface programming paths for this ASIC generation.

Risks:
- Several enums represent hardware encodings, not abstract types; reusing them outside the exact register/message context can cause silent misprogramming.
- Multiple generations/views of debug block IDs (`current`, `OLD`, `BY2/...`) can be confused easily; names are similar but numeric spaces differ.
- Large format enums include reserved holes and near-duplicate names (`COLOR_*`, `FMT_*`, `IMG_DATA_FORMAT_*`), so cross-family or cross-register substitution is unsafe.
- Constants such as `SMC_MSG_*` are effectively firmware ABI; changing or misreading them would break host/firmware communication.

Study notes:
- Separate the file mentally into four domains: SMC firmware ABI, debug block taxonomy, tiling/address config, and format encodings.
- `SMC_MSG_*` is the most operationally important subset for power-management command flow.
- The tiling and format enums are hardware encoding tables, useful when decoding register fields or firmware tables rather than as general-purpose rendering abstractions.
- The presence of `*_OLD` and `*_BY*` variants is a clue that tooling/perf infrastructure needs alternate block-ID projections for different aggregation granularities.
