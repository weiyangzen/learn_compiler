## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu9_driver_if.h`
Purpose: ABI header for the SMU9 driver/firmware interface. It defines the packed PowerPlay table (`PPTable_t`), watermark/AVFS tables, table IDs, and bitfields/messages the host driver uses when exchanging structured data with SMU firmware.

Important symbols/configuration:
- `SMU9_DRIVER_IF_VERSION 0xE` is the compatibility gate; the file explicitly requires version bumps on any struct layout change.
- DPM sizing macros (`NUM_*_DPM_LEVELS`) shape all fixed arrays and therefore the wire layout.
- `PPTable_t` is the core firmware-consumed configuration blob: limits, clocks, voltages, fan behavior, GPIO/I2C wiring, AVFS/aging parameters, PCIe link states, ULV data, and ACG settings.
- `Watermarks_t`, `AvfsTable_t`, `AvfsDebugTable_t`, and `AvfsFuseOverride_t` are additional SMU transfer tables selected via `TABLE_*`.

Dependencies:
- Includes `smu9.h`; relies on fixed-width integer types and whatever that header contributes.
- Uses `#pragma pack(push, 1)` for binary layout stability.

Integration role:
- Host code fills these structures in DRAM and sends them with `SMC_MSG_TransferTableDram2Smu`/`Smu2Dram`.
- Message-side table IDs and flags here must match firmware expectations exactly.

Risks:
- `float` fields in `AvfsTable_t`/`AvfsDebugTable_t` make ABI/compiler assumptions explicit; firmware and host must agree on representation.
- Packed structs plus many array-count macros make silent breakage likely if one side changes counts or field order.
- `#ifdef PPTABLE_V10_SMU_VERSION` is always true in this file as written, so the `uint32_t` fallback layout is effectively dead here.

Study notes:
- Treat this as a firmware contract, not ordinary C data modeling.
- Pay attention to units in comments: MHz, 10KHz, SVI2 VID, Celsius, mOhms, etc.
- The DIDT masks/shifts and margin-removal bits are likely consumed by SMU message handlers elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu_ucode_xfer_cz.h`
Purpose: Carrizo-era SMU microcode transfer/job-list format. It describes how the driver lays out task lists for saving/restoring/loading firmware and registers.

Important symbols/configuration:
- Task/job enums define the mini command language: `TASK_TYPE_*`, `TASK_ARG_*`, `JOB_*`.
- `struct SMU_Task` carries task type, address, size, and linked-list style `next`.
- `struct TOC` contains a fixed `JobList[32]` and a flexible `tasks[]` array.
- `UCODE_ID_*`, masks, and byte sizes enumerate supported microcode blobs.
- Metadata command encodings (`METADATA_CMD_*`) define register patch behaviors and save/load applicability.

Dependencies:
- Pure header-level definitions; depends only on integer types being available through includers.

Integration role:
- Driver code can build a TOC/task graph in memory and hand it to SMU for coordinated ucode/register save/restore flows across suspend/resume or init paths.

Risks:
- Flexible array `tasks[]` requires careful allocation and total-size accounting.
- Hardcoded per-ucode sizes and IDs are firmware/hardware-specific; stale constants would corrupt transfers.
- `END_OF_TASK_LIST` and `IGNORE_JOB` are sentinel values that must not collide with valid indices.

Study notes:
- This is closer to a firmware job descriptor format than a Linux-internal API.
- The metadata mode structs encode different register write/read semantics; mode choice matters for resume correctness.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu_ucode_xfer_vi.h`
Purpose: VI-generation SMU DRAM TOC format for microcode and metadata blobs.

Important symbols/configuration:
- `SMU_DRAMData_TOC_VERSION`, `SMU_MAX_ENTRIES`, `SMU_FB_SIZE_BYTES`, `SMU_DIGEST_SIZE_BYTES` define the container format limits.
- `UCODE_ID_*` enumerates firmware images and metadata payload classes; some IDs are sparse (`32+`) for later/auxiliary items.
- `struct SMU_Entry` describes one entry’s ID, version, image/meta addresses, size, flags, and register-entry count.
- `struct SMU_DRAMData_TOC` is the top-level header with fixed `entry[SMU_MAX_ENTRIES]`.

Dependencies:
- Endianness-sensitive layout via `#ifndef __BIG_ENDIAN`; field order changes depending on build target.
- Otherwise standalone.

Integration role:
- Driver/firmware share this TOC in DRAM when locating ucode images and associated metadata/register restore payloads.

Risks:
- Endianness branch means cross-architecture compatibility depends on both producer and consumer building with the same assumptions.
- `SMU_MAX_ENTRIES` is 12, but the ID list is larger; not all IDs fit simultaneously in one TOC.
- The packed meaning is implicit; there is no explicit `__packed`, so compiler ABI assumptions matter.

Study notes:
- Compare this with `smu_ucode_xfer_cz.h`: VI uses a fixed TOC/entry list, CZ uses task lists/jobs.
- `UCODE_FLAG_UNHALT_MASK` likely affects post-load firmware execution semantics.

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

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/tonga_ppsmc.h`
Purpose: Tonga/SMU7-era SMC protocol definition: message IDs, result codes, state flags, thermal/fan constants, and event bits.

Important symbols/configuration:
- Large `PPSMC_MSG_*` namespace covers DPM control, power gating, thermal/fan actions, PCIe, UVD/VCE/ACP/SAMU, ucode loading, DRAM logging, telemetry, etc.
- `PPSMC_Result_*` and `PPSMC_isERROR` define response handling.
- Bitflags such as `PPSMC_SYSTEMFLAG_*`, `PPSMC_DPM2FLAGS_*`, and `PPSMC_STATEFLAG_*` configure SMC behavior.
- `PPSMC_DISPLAY_WATERMARK_LOW/HIGH` and `FDO_MODE_*` are referenced by DPM/fan tables.

Dependencies:
- Standalone protocol header; intended for code that already has SMU7 table definitions.

Integration role:
- Drivers send these numeric messages to firmware registers and interpret response/event bits.
- Many message IDs are used by backend code such as `ci_smumgr.c` for freeze/unfreeze and feature control.

Risks:
- Very large flat message space increases risk of ASIC-family drift or wrong-header reuse.
- There are duplicated numeric values in the Trinity-specific section (`0x122`/`0x123`/`0x124` reused with different names), so context matters.
- Protocol is numeric-only; misuse is easy without matching firmware documentation.

Study notes:
- This is the command vocabulary for SMU7-class parts.
- When reading backend code, map message constants here to the actual firmware side effects.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega10_ppsmc.h`
Purpose: Vega10 SMU message/response protocol definition.

Important symbols/configuration:
- `SMU_UCODE_VERSION 0x001c0800` pins the expected firmware generation.
- `PPSMC_MSG_*` enumerates a smaller, more structured command set than older SMU7 headers: feature masks, table transfers, BACO, min/max clock index controls, telemetry reads, display clock requests, ACG, package power, DIDT, etc.
- `PPSMC_Message_Count` gives an upper bound for message IDs.

Dependencies:
- Standalone protocol header with packed scope only.

Integration role:
- Used by Vega10 SMU manager code to negotiate driver interface version, transfer PP/WM/metrics tables, and control clocks/thermals/features.

Risks:
- Message semantics are tightly coupled to the matching `smu9_driver_if.h` table definitions.
- `typedef int PPSMC_Msg` differs from other generations that use fixed-width unsigned types; code assuming uniform type width can be brittle.

Study notes:
- Compared with Tonga, this generation leans more on structured table transfer and explicit feature enable/disable messages.
- Message set lines up with SMU9 concepts like driver DRAM/table addresses and clock indices.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega12/smu9_driver_if.h`
Purpose: Vega12-specific evolution of the SMU9 driver interface, with larger clock tables, feature masks, richer PP table content, metrics, overdrive, and activity-monitor coefficients.

Important symbols/configuration:
- `SMU9_DRIVER_IF_VERSION 0x10` and `PPTABLE_V12_SMU_VERSION 1` signal a newer ABI than the generic SMU9 header.
- Feature bits/masks (`FEATURE_*`) split SMU capabilities into a 32-bit control plane.
- `PPTable_t` is substantially richer: `FeaturesToRun[2]`, `DpmDescriptor[PPCLK_COUNT]`, per-clock frequency tables, Tdpm/fan/AVFS/telemetry/spread-spectrum/VR mapping fields, and many reserved paddings.
- Additional runtime-facing tables: `DriverSmuConfig_t`, `OverDriveTable_t`, `SmuMetrics_t`, `Watermarks_t`, `AvfsDebugTable_t`, `AvfsFuseOverride_t`, `DpmActivityMonitorCoeffInt_t`.
- Table IDs expand to include metrics, driver config, activity monitor coefficients, and overdrive.

Dependencies:
- Standalone except for standard integer types supplied by includers.
- Uses packed structs extensively.

Integration role:
- This is the host<->firmware binary contract for Vega12 SMU operations: boot configuration, metrics collection, overdrive programming, and activity-tuning data exchange.

Risks:
- Array sizes differ materially from older SMU9 (`NUM_GFXCLK_DPM_LEVELS 16`, separate VCLK/DCLK/ECLK/disp/pix/phy tables), so mixing headers across ASICs would corrupt layouts.
- Multiple reserved/padding regions imply firmware consumes exact offsets, not just named fields.
- `FeaturesToRun[2]` plus 32 feature bits suggests a partially future-proofed interface; code must know which word each feature lives in.

Study notes:
- This header supersedes rather than lightly extends the generic SMU9 contract.
- `SmuMetrics_t` is the most direct runtime status structure; `PPTable_t` is the configuration structure.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega12_ppsmc.h`
Purpose: Vega12 SMU message protocol header.

Important symbols/configuration:
- `SMU_UCODE_VERSION 0x00270a00` marks the firmware line expected by this driver.
- Message IDs focus on split feature masks (`Low`/`High`), table transfer, DPM min/max by frequency, PCIe override, power-source notifications, GFXOFF, ACG, serial reads, and RPM/fan/thermal controls.
- `PPSMC_Result` and `PPSMC_Msg` define reply/request types.

Dependencies:
- Works in tandem with `vega12/smu9_driver_if.h`; many messages act on tables/structures defined there.

Integration role:
- Driver-side SMU manager sends these message IDs after staging data structures in DRAM or when applying runtime policy changes.

Risks:
- Feature control is split across low/high masks; callers must manage 64-bit feature state coherently.
- Message numbering is similar to Vega20 but not guaranteed identical in semantics; per-ASIC header selection matters.

Study notes:
- This header and the Vega12 driver-interface header together form the complete control/data plane for Vega12.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega20_ppsmc.h`
Purpose: Vega20 SMU protocol definition, closely related to Vega12 but with later message additions.

Important symbols/configuration:
- Same general response code set as Vega12.
- Message IDs include Vega20-specific controls like `SetXgmiMode`, `RunAfllBtc`, `ExitBaco`, MP1 reset/shutdown prep, multi-GPU fan boost limit, AVFS voltage query, VDCI BACO workaround, and `DFCstateControl`.
- `PPSMC_Result`/`PPSMC_Msg` are widened to `uint32_t`.

Dependencies:
- Standalone protocol header.

Integration role:
- Backend code for Vega20 uses this numeric protocol to control firmware-managed clocks/power/features and retrieve debug/voltage data.

Risks:
- Type-width change from 16-bit/`int` to 32-bit is easy to overlook in generic helpers.
- One legacy message is commented out (`GfxDeviceDriverReset`), which hints at protocol churn across firmware versions.

Study notes:
- Compare directly against Vega12 when tracing cross-generation differences; most core message meanings persist, but later ASIC controls are added near the tail.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/Makefile`
Purpose: Build-list fragment for the SMU manager subcomponent.

Important symbols/configuration:
- `SMU_MGR` enumerates per-family backend objects: `smu8`, `tonga`, `fiji`, `polaris10`, `iceland`, `smu7`, `vega10`, `smu10`, `ci`, `vega12`, `vegam`, `smu9`, `vega20`.
- `AMD_PP_SMUMGR` prefixes each object with `$(AMD_PP_PATH)/smumgr/`.
- `AMD_POWERPLAY_FILES += $(AMD_PP_SMUMGR)` exports the object list to the parent build.

Dependencies:
- Assumes `AMD_PP_PATH` and `AMD_POWERPLAY_FILES` are defined by upper-level make logic.

Integration role:
- This is the inclusion point that makes `ci_smumgr.c` and peers part of the PowerPlay build.

Risks:
- Backend registration is manual; missing an object here silently excludes that SMU manager.
- Ordering generally should not matter for objects, but consistency helps when correlating backend availability.

Study notes:
- Useful for scoping the architecture: one generic interface, many ASIC-specific implementations.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.c`
Purpose: ASIC-specific SMU manager implementation for CI/Hawaii/Bonaire/Saturn-class SMU7 hardware. It uploads SMU firmware, discovers firmware header offsets, constructs and uploads the SMU DPM table, memory-controller tables, PM fuses, and fan tables, and exposes the `pp_smumgr_func` vtable.

Important symbols/configuration:
- SRAM access helpers: `ci_set_smc_sram_address`, `ci_copy_bytes_to_smc`, `ci_read_smc_sram_dword`.
- Firmware bring-up: `ci_load_smc_ucode`, `ci_upload_firmware`, `ci_process_firmware_header`, `ci_start_smc`, `ci_stop_smc`.
- DPM table population pipeline: `ci_init_smc_table` orchestrates graphics/memory/link/ACPI/UVD/VCE/ACP/boot/BAPM/VR/ULV setup and uploads nearly the entire `SMU7_Discrete_DpmTable`.
- Clock parameter generation: `ci_calculate_sclk_params`, `ci_calculate_mclk_params`, plus helpers for phase shedding, deep sleep divider, strobe/EDC thresholds, and dependency-table voltage lookup.
- Memory-controller programming: MC register table conversion/upload and DRAM timing table generation (`ci_initialize_mc_reg_table`, `ci_program_memory_timing_parameters`, `ci_update_and_upload_mc_reg_table`).
- Runtime adjustment: `ci_update_dpm_settings`, `ci_update_uvd_smc_table`, `ci_update_vce_smc_table`, `ci_update_sclk_threshold`.
- Static per-device defaults are encoded in `defaults_*` tables and selected by PCI device ID.

Dependencies:
- Heavy dependence on broader AMDGPU PowerPlay infrastructure: `pp_hwmgr`, `smu7_hwmgr`, AtomBIOS helpers (`atomctrl_*`), register access macros (`PHM_*`, `cgs_*`), firmware metadata (`cgs_get_firmware_info`), and SMU7 table/layout types from headers not shown here.
- Uses many hardware register definition headers for SMU, DCE, BIF, GFX, GMC blocks.

Integration role:
- This file is the concrete SMU backend behind the generic declarations in `smumgr.h`.
- The final `ci_smu_funcs` structure wires CI-specific implementations into higher-level PowerPlay control flow.

Risks:
- Binary-layout sensitivity is high: many writes use `offsetof(...)` into firmware-owned tables and raw SMC SRAM addresses.
- Endianness conversions are pervasive and uneven; missing one field would create silent firmware misconfiguration.
- Some helpers log errors but still return `0` (`ci_send_msg_to_smc`), which weakens error propagation.
- Thresholds and device-ID quirks are hardcoded, including revision-specific memory-level patches and magic values like `0x40035`, `40000`, and `SMC_RAM_END 0x40000`.
- Several paths assume dependency tables exist and counts align; assertions guard some, but not all, combinations.

Study notes:
- The core flow is: upload firmware -> read firmware header offsets -> build `smc_state_table` in host memory -> upload to SMC SRAM -> optionally push PM fuses, fan table, MC timing/register tables -> start SMC.
- For understanding runtime behavior, focus on `ci_init_smc_table`, `ci_populate_all_graphic_levels`, `ci_populate_all_memory_levels`, and `ci_update_dpm_settings`.
- For suspend/resume or firmware issues, inspect SRAM access helpers and header-offset discovery first.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.h`
Purpose: Private data definitions for the CI SMU manager backend.

Important symbols/configuration:
- DPM-size constants: `SMU__NUM_SCLK_DPM_STATE`, `SMU__NUM_MCLK_DPM_LEVELS`, `SMU__NUM_LCLK_DPM_LEVELS`, `SMU__NUM_PCIE_DPM_LEVELS`.
- `struct ci_pt_defaults` stores per-board PowerTune/BAPM default parameters consumed by `ci_smumgr.c`.
- `struct ci_mc_reg_entry` and `struct ci_mc_reg_table` represent host-side memory-controller register timing tables before conversion/upload.
- `struct ci_smumgr` is the backend private state: SRAM offsets, the assembled SMU DPM table, PM fuse blob, selected defaults, MC register data, and MC register table metadata.

Dependencies:
- Includes `smu7_discrete.h`, `pp_endian.h`, and `ppatomctrl.h`, so it depends on SMU7 table types and AtomBIOS MC-reg types.

Integration role:
- Allocated as `hwmgr->smu_backend` by `ci_smu_init`; all CI backend functions read/write this state while building and pushing firmware tables.

Risks:
- Struct members mirror firmware-facing objects (`SMU7_Discrete_DpmTable`, `SMU7_Discrete_PmFuses`), so size/layout drift in included headers changes memory footprint and expectations.
- `validflag` is only 16 bits while register-array sizes come from macros elsewhere; assumptions about max register count must hold.

Study notes:
- This header is the minimal map of persistent backend state used across the large implementation file.
- When tracing a CI power-management bug, inspect how `ci_smumgr` fields are filled in `ci_process_firmware_header`, `ci_initialize_mc_reg_table`, and `ci_init_smc_table`.
