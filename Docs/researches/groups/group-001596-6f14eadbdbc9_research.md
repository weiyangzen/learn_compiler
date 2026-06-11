## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/polaris10_smumgr.c`
Purpose: Polaris10-family SMU manager implementation for SMU7-era discrete GPUs. It boots SMU firmware, discovers firmware table offsets, builds and uploads the SMU74 DPM table, pushes power/thermal/AVFS policy, and exposes the `pp_smumgr_func` vtable used by higher powerplay code.

Important symbols/configuration: large static defaults drive behavior: `polaris10_power_tune_data_set_array`, `Range_Table`, AVFS graphics/memory bootstrap levels, `POLARIS10_SMC_SIZE`, `VDDC_VDDCI_DELTA`, `SMC_RAM_END`. Core entrypoints are `polaris10_start_smu`, `polaris10_init_smc_table`, `polaris10_process_firmware_header`, `polaris10_update_dpm_settings`, and the exported `polaris10_smu_funcs`. The file heavily populates `SMU74_Discrete_DpmTable`, `SMU74_Discrete_PmFuses`, and related SMU74 ABI structs.

Dependencies: built on `smu7_smumgr` helpers for SRAM IO, firmware upload, message passing, and power-virus setup; on atom BIOS helpers (`atomctrl_*`) for dividers, timings, efuses, GPIO assignments, AVFS, and MC tables; on `pp_hwmgr`/`smu7_hwmgr`/PPTable structures for runtime policy; and on raw register access macros (`cgs_*`, `PHM_*`, `WREG`-style indirect fields).

Integration role: this is the ASIC-specific layer between generic powerplay (`smumgr.c`) and the Polaris SMU firmware ABI. It translates PPTable and runtime DPM state into firmware-resident tables, including graphics/memory/link/ACPI/UVD/VCE/SAMU levels, thermal/fan policy, VR routing, clock stretching, AVFS, and PM fuse programming.

Risks: `polaris10_get_dependency_volt_by_clk()` has visible edge-case hazards in the “clock above max table entry” path: one branch writes VDDCI using `VDDC_SHIFT`, and another uses `dep_table->entries[i]` after `i == count`, which looks out-of-bounds. Many SMU message wrappers ignore returned failure codes beyond logging. Several code paths depend on precise host/SMC endian conversions and packed-offset writes into SMU SRAM; mistakes here are firmware ABI breakage, not normal C bugs. `atomctrl_get_pp_assign_pin()` success handling appears inconsistent with other atomctrl call sites in this subset, worth verifying before trusting GPIO setup behavior.

Study notes: follow the control flow in this order: `polaris10_smu_init` -> `polaris10_start_smu` -> `polaris10_process_firmware_header` -> `polaris10_init_smc_table`. The table-population helpers are grouped by domain and mostly write directly into `smu_data->smc_state_table` before one bulk upload. AVFS support is layered: hardware presence check, per-boot table population, then runtime enable via `polaris10_thermal_avfs_enable`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/polaris10_smumgr.h`
Purpose: private Polaris10 SMU manager declarations and per-backend state.

Important symbols/configuration: `SMC_RAM_END` limits SRAM access. `struct polaris10_pt_defaults` defines PowerTune/BAPM default fields mirrored by the `.c` static dataset. `struct polaris10_range_table` caches computed SCLK transition frequency bounds. `struct polaris10_smumgr` extends `smu7_smumgr` with the live `SMU74_Discrete_DpmTable`, ULV settings, PM fuse table image, range table, selected default-set pointer, BIF SCLK table, and MC register table.

Dependencies: requires SMU74/SMU7 ABI headers and `pp_endian.h`; `NUM_SCLK_RANGE`, `SMU74_*` constants, and `pp_atomctrl_mc_reg_table` come from included headers.

Integration role: this is the concrete `hwmgr->smu_backend` payload for Polaris10. Other code downcasts `hwmgr->smu_backend` to this type to access staged firmware tables and offsets.

Risks: layout is firmware-ABI-sensitive because many helpers bulk-copy embedded structs into SMU memory. Any upstream struct definition change can silently alter transfer sizes or offsets.

Study notes: compare this struct with `smu7_smumgr` to see which state is generic firmware plumbing vs Polaris-specific table staging.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu10_smumgr.c`
Purpose: SMU10 manager for Raven-era SOC15 hardware. It provides MP1 message transport, allocates host-visible SMU tables, verifies the driver/firmware interface version, and exposes a small SMU table transfer API.

Important symbols/configuration: `MAX_SMU_TABLE` backing store is used for `SMU10_WMTABLE` and `SMU10_CLOCKTABLE`. Message helpers are `smu10_wait_for_response`, `smu10_send_msg_to_smc`, and `smu10_send_msg_to_smc_with_parameter`; table transfers are `smu10_copy_table_from_smc` and `smu10_copy_table_to_smc`. `smu10_smu_init` allocates VRAM/GTT BOs for `Watermarks_t` and `DpmClocks_t`.

Dependencies: uses SOC15 register macros (`RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`), amdgpu BO/HDP helpers, SMU10 firmware interface constants (`PPSMC_MSG_*`, `TABLE_*`, `SMU10_DRIVER_IF_VERSION`), and the generic `smumgr` message wrapper.

Integration role: unlike Polaris/SMU7 table-by-offset programming, SMU10 talks to firmware through explicit shared DRAM tables. Higher layers use the function table `smu10_smu_funcs` for message transport and `smc_table_manager`.

Risks: both send-message functions log firmware-side failures but still return `0`, so callers may treat failed SMU commands as success. `smu10_verify_smc_interface` tolerates exactly two interface versions; that is deliberate but brittle. Cleanup only frees two table entries, so adding new table IDs requires matching finalization work.

Study notes: the pattern here is “allocate BO -> tell SMU host physical address -> request transfer.” This is a clear contrast with SMU7’s direct SRAM writes.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu10_smumgr.h`
Purpose: private SMU10 backend state and shared table metadata.

Important symbols/configuration: `struct smu_table_entry` records version, byte size, firmware table ID, GPU address, CPU pointer, and BO handle. `struct smu_table_array` is a fixed `MAX_SMU_TABLE` array. `struct smu10_smumgr` currently only wraps that array.

Dependencies: depends on `rv_ppsmc.h` and `smu10_driver_if.h` for table IDs and layout expectations, plus amdgpu BO types.

Integration role: `hwmgr->smu_backend` storage for SMU10. Table copy helpers index into this structure by table ID.

Risks: the implementation assumes table IDs map cleanly onto fixed array indexes; expanding firmware tables without increasing `MAX_SMU_TABLE` or auditing all call sites will break transfers.

Study notes: small header because most protocol specifics live in firmware interface headers, not here.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu7_smumgr.c`
Purpose: generic SMU7 support layer shared by multiple ASIC-specific managers. It handles SMU SRAM access, messaging, firmware upload/load sequencing, generic buffer allocation, and the optional “power virus” setup used by AVFS/BTC flows.

Important symbols/configuration: `smu7_copy_bytes_to_smc`, `smu7_read_smc_sram_dword`, `smu7_write_smc_sram_dword`, `smu7_send_msg_to_smc`, `smu7_send_msg_to_smc_with_parameter`, `smu7_request_smu_load_fw`, `smu7_check_fw_load_finish`, `smu7_upload_smu_firmware_image`, `smu7_init`, `smu7_smu_fini`. `SMU7_SMC_SIZE` bounds firmware upload. `smu7_populate_single_firmware_entry` builds `SMU_DRAMData_TOC` entries from CGS firmware metadata.

Dependencies: relies on CGS firmware discovery, amdgpu BO allocation, SMU message/register macros, and shared ucode IDs/masks. Includes `polaris10_pwrvirus.h` for static power-virus register scripts.

Integration role: ASIC-specific managers like Polaris embed `struct smu7_smumgr` and call these helpers to avoid reimplementing SRAM IO and firmware transport. It is the common plumbing beneath `polaris10_smumgr.c`.

Risks: message senders again return success even when SMU response codes indicate unsupported or failed commands. SRAM copy code is endian/order sensitive and assumes aligned/bounded accesses. Firmware TOC construction differs for VF vs non-VF mode and conditionally strips a 20-byte digest; that path is easy to regress if firmware packaging changes.

Study notes: read `smu7_request_smu_load_fw()` carefully; it shows the exact firmware components the SMU expects, how the TOC is built, and how VF/non-VF mode diverges. `smu7_init()` also determines `hwmgr->avfs_supported` based on hardware presence plus feature mask.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu7_smumgr.h`
Purpose: shared SMU7 backend declarations and function prototypes.

Important symbols/configuration: `struct smu7_buffer_entry` abstracts a kernel BO allocation; `struct smu7_smumgr` stores the main SMU BOs, generated TOC pointer, discovered firmware-header offsets (`soft_regs_start`, `dpm_table_start`, `fan_table_start`, etc.), security mode, and AVFS/BTC knobs. Declares the generic SRAM/message/firmware helper API.

Dependencies: expects `SMU_DRAMData_TOC` and amdgpu BO types from included/transitive headers. Defines `SMC_RAM_END` as the visible SRAM limit.

Integration role: embedded by ASIC-specific SMU7 backends, notably Polaris10, to share resource ownership and discovered firmware metadata.

Risks: the offset fields are later used as raw indirect-register addresses; stale or partially initialized values can corrupt unrelated SMU memory. Ownership is also nontrivial: the backend is freed in `smu7_smu_fini`, so wrappers must not double-free subclass storage.

Study notes: this header is the map for what the generic layer remembers after `process_firmware_header()` and `smu7_init()`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.c`
Purpose: SMU8 manager for Carrizo/Stoney-class fusion parts. It allocates scratch buffers, builds a TOC/job list for firmware load/save/restore tasks, sends SMU messages, transfers a Fusion clock table, and loads graphics microcode through SMU-managed jobs.

Important symbols/configuration: `firmware_list` enumerates required ucode assets. TOC construction is split across helpers like `smu8_smu_construct_toc_for_bootup`, `..._for_vddgfx_enter/exit`, `..._for_power_profiling`, and `..._for_clock_table`. `smu8_request_smu_load_fw` initializes jobs, executes TOC entries, then validates `UcodeLoadStatus`. `smu8_download_pptable_settings`/`smu8_upload_pptable_settings` shuttle the fusion clock table through a scratch buffer.

Dependencies: uses SMU8 firmware header structs, TOC/task formats, PP message IDs, CGS firmware discovery, amdgpu BOs, and raw MP0/MP1 register access. Some tasks are chip-specific (`CHIP_STONEY` aliases SDMA1 and MEC JT2).

Integration role: this is a more script-like firmware loader than SMU7/10. Instead of direct DPM-table authoring, it prepares task descriptors the firmware executes to save/restore/load microcode and scratch state.

Risks: TOC construction depends on buffer indexing and `toc_entry_used_count`; off-by-one mistakes would be catastrophic and are hard to debug. Several helper paths ignore nonfatal firmware omissions by just skipping unavailable CGS firmware entries. `smu8_send_msg_to_smc_with_parameter` returns timeout status, unlike some other SMU generations, so caller expectations differ across backends.

Study notes: the interesting concept here is the firmware job system. Trace `smu8_smu_construct_toc()` and compare the resulting jobs with the execution sequence in `smu8_request_smu_load_fw()`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.h`
Purpose: SMU8 backend definitions for TOC/scratch-buffer based firmware management.

Important symbols/configuration: `enum smu8_scratch_entry` names both firmware blobs and scratch data blocks. `struct smu8_buffer_entry` adds a `firmware_ID` tag over BO metadata. `struct smu8_ih_meta_data` and `smu8_register_index_data_pair` describe IH restore metadata. `struct smu8_smumgr` tracks TOC indices, used-byte accounting, and multiple buffer arrays.

Dependencies: constants such as `MAX_NUM_FIRMWARE`, `MAX_NUM_SCRATCH`, and special scratch sizes shape BO sizing in the `.c` file.

Integration role: this is the in-memory bookkeeping for SMU8’s job/TOC loader model.

Risks: several arrays are fixed-size and populated procedurally. Adding firmware types or scratch consumers requires auditing capacity constants and the TOC builder together.

Study notes: the enum order matters because code often searches buffers by `firmware_ID` rather than by separate maps.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu9_smumgr.c`
Purpose: minimal SMU9/Vega-era message transport layer. It checks whether MP1 firmware is running and provides message/argument access over SOC15 registers, with a separate path for SR-IOV-style `pp_one_vf` mode.

Important symbols/configuration: `smu9_is_smc_ram_running`, `smu9_wait_for_response`, `smu9_send_msg_to_smc`, `smu9_send_msg_to_smc_with_parameter`, `smu9_get_argument`. The main distinction is register selection: VF mode uses C2PMSG 101/102/103 instead of 66/82/90.

Dependencies: SOC15 and PCIe register access macros, Vega include files, and `pp_hwmgr` flags such as `pp_one_vf`.

Integration role: this file is infrastructure, not a full table manager. It gives higher Vega power-management code the common SMU mailbox operations.

Risks: like SMU10, send helpers report bad SMU return codes via logging but still return `0`. Any caller depending on return status alone will miss firmware-side rejection. VF/non-VF register split is easy to break if platform detection changes.

Study notes: useful mainly as a protocol reference for how SMU mailbox plumbing changed from SMU7’s indirect-register interface to SOC15 message registers.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu9_smumgr.h`
Purpose: public declarations for the small SMU9 transport API.

Important symbols/configuration: exposes `smu9_is_smc_ram_running`, `smu9_send_msg_to_smc`, `smu9_send_msg_to_smc_with_parameter`, and `smu9_get_argument`.

Dependencies: relies on `struct pp_hwmgr` from transitive includes.

Integration role: lets other Vega power-management code bind to the SMU9 mailbox helpers without seeing implementation details.

Risks: none beyond the transport semantics inherited from the `.c` file.

Study notes: header is intentionally tiny because the backend carries little local state here.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smumgr.c`
Purpose: generic dispatcher/wrapper layer for SMU managers. It publishes firmware module requirements, serializes SMU mailbox traffic with `hwmgr->msg_lock`, and forwards feature-specific operations through the `pp_smumgr_func` vtable.

Important symbols/configuration: `MODULE_FIRMWARE(...)` lines declare required SMU firmware blobs. Wrappers include `smum_send_msg_to_smc`, `smum_send_msg_to_smc_with_parameter`, `smum_init_smc_table`, `smum_update_smc_table`, `smum_process_firmware_header`, `smum_populate_all_graphic_levels`, `smum_is_dpm_running`, `smum_smc_table_manager`, and others.

Dependencies: depends on `hwmgr->smumgr_funcs` being correctly populated by ASIC-specific backends. Linux mutex locking protects shared SMU mailbox access.

Integration role: this is the stable interface the rest of powerplay uses. It hides backend differences across SMU7/8/9/10 and centralizes null-check behavior.

Risks: wrapper behavior is only as strong as backend implementations; several backends return success despite firmware-level failures, and these wrappers will propagate that. Some wrappers silently return default values when hooks are absent, which can mask incomplete backend implementations.

Study notes: start here to understand the architecture. The function-pointer table is the contract; each generation-specific file only implements the subset it needs.
