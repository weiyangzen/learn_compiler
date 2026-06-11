# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu7_smumgr.h

Source group: `group-001596-6f14eadbdbc9`
Grouped report: `Docs/researches/groups/group-001596-6f14eadbdbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu7_smumgr.h`
Purpose: shared SMU7 backend declarations and function prototypes.

Important symbols/configuration: `struct smu7_buffer_entry` abstracts a kernel BO allocation; `struct smu7_smumgr` stores the main SMU BOs, generated TOC pointer, discovered firmware-header offsets (`soft_regs_start`, `dpm_table_start`, `fan_table_start`, etc.), security mode, and AVFS/BTC knobs. Declares the generic SRAM/message/firmware helper API.

Dependencies: expects `SMU_DRAMData_TOC` and amdgpu BO types from included/transitive headers. Defines `SMC_RAM_END` as the visible SRAM limit.

Integration role: embedded by ASIC-specific SMU7 backends, notably Polaris10, to share resource ownership and discovered firmware metadata.

Risks: the offset fields are later used as raw indirect-register addresses; stale or partially initialized values can corrupt unrelated SMU memory. Ownership is also nontrivial: the backend is freed in `smu7_smu_fini`, so wrappers must not double-free subclass storage.

Study notes: this header is the map for what the generic layer remembers after `process_firmware_header()` and `smu7_init()`.
