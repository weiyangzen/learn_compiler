# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smumgr.h

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smumgr.h`
Purpose: Common SMU manager front-door API used by the PowerPlay layer to interact with family-specific SMU implementations.

Important symbols/configuration:
- Enums classify table types (`SMU_UVD_TABLE`, etc.), object types (`SMU_SoftRegisters`, `SMU_Discrete_DpmTable`), members for offset lookup, macro-definition queries, and SMU9/SMU10 table IDs.
- Function declarations cover firmware messaging, PPT download/upload, table management, DPM population, AVFS/fan setup, offset lookup, and SMU stop.

Dependencies:
- Includes `linux/types.h`, `amd_powerplay.h`, and `hwmgr.h`.
- API centers on `struct pp_hwmgr *`.

Integration role:
- Family-specific managers like `ci_smumgr.c` implement the function table behind these helpers; higher layers use this interface instead of coding to ASIC-specific details.

Risks:
- The enums are effectively ABI between generic code and family backends; missing switch coverage can silently return 0 or no-op.
- `smum_smc_table_manager` takes raw `uint8_t *table` plus `table_id`; correctness depends entirely on matching the right struct to the right ID.

Study notes:
- This header is the abstraction seam between common PowerPlay logic and ASIC-specific SMU drivers.
- `get_offsetof`/`get_mac_definition` indicate generic code sometimes needs backend-specific layout constants rather than direct struct access.
