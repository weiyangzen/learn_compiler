# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_common.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_common.h`
Purpose: umbrella include for SMU7 discrete powerplay code, pulling in the SMC message definitions, CGS/common interfaces, register header sets, and the SMU74 generation-specific table headers.

Important symbols/configuration: no new types are defined; the important content is the include graph: `smu7_ppsmc.h`, `cgs_common.h`, SMU register headers (`smu_7_1_3_*`, `gmc_8_1_*`, `bif_5_0_*`, `dce_10_0_*`, `gfx_8_0_*`, `oss_3_0_*`), plus `smu74.h` and `smu74_discrete.h`.

Dependencies/integration role: this header centralizes the exact register-definition and SMU-table generation chosen for the surrounding powerplay implementation. It ties policy structs to hardware register namespaces.

Risks: hardwiring `smu74.h`/`smu74_discrete.h` in a “common” header suggests this common layer is actually ASIC-family-specific; include-order and macro pollution risks are high because many large register headers are imported transitively.

Study notes: useful mainly for understanding compile-time wiring: code including `smu7_common.h` gets both generic SMC command IDs and one concrete discrete table generation plus a large MMIO register surface.
