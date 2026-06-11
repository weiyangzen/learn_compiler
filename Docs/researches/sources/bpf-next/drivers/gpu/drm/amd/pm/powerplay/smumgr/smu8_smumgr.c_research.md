# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.c

Source group: `group-001596-6f14eadbdbc9`
Grouped report: `Docs/researches/groups/group-001596-6f14eadbdbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.c`
Purpose: SMU8 manager for Carrizo/Stoney-class fusion parts. It allocates scratch buffers, builds a TOC/job list for firmware load/save/restore tasks, sends SMU messages, transfers a Fusion clock table, and loads graphics microcode through SMU-managed jobs.

Important symbols/configuration: `firmware_list` enumerates required ucode assets. TOC construction is split across helpers like `smu8_smu_construct_toc_for_bootup`, `..._for_vddgfx_enter/exit`, `..._for_power_profiling`, and `..._for_clock_table`. `smu8_request_smu_load_fw` initializes jobs, executes TOC entries, then validates `UcodeLoadStatus`. `smu8_download_pptable_settings`/`smu8_upload_pptable_settings` shuttle the fusion clock table through a scratch buffer.

Dependencies: uses SMU8 firmware header structs, TOC/task formats, PP message IDs, CGS firmware discovery, amdgpu BOs, and raw MP0/MP1 register access. Some tasks are chip-specific (`CHIP_STONEY` aliases SDMA1 and MEC JT2).

Integration role: this is a more script-like firmware loader than SMU7/10. Instead of direct DPM-table authoring, it prepares task descriptors the firmware executes to save/restore/load microcode and scratch state.

Risks: TOC construction depends on buffer indexing and `toc_entry_used_count`; off-by-one mistakes would be catastrophic and are hard to debug. Several helper paths ignore nonfatal firmware omissions by just skipping unavailable CGS firmware entries. `smu8_send_msg_to_smc_with_parameter` returns timeout status, unlike some other SMU generations, so caller expectations differ across backends.

Study notes: the interesting concept here is the firmware job system. Trace `smu8_smu_construct_toc()` and compare the resulting jobs with the execution sequence in `smu8_request_smu_load_fw()`.
