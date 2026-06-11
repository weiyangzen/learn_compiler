# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu7_smumgr.c

Source group: `group-001596-6f14eadbdbc9`
Grouped report: `Docs/researches/groups/group-001596-6f14eadbdbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu7_smumgr.c`
Purpose: generic SMU7 support layer shared by multiple ASIC-specific managers. It handles SMU SRAM access, messaging, firmware upload/load sequencing, generic buffer allocation, and the optional “power virus” setup used by AVFS/BTC flows.

Important symbols/configuration: `smu7_copy_bytes_to_smc`, `smu7_read_smc_sram_dword`, `smu7_write_smc_sram_dword`, `smu7_send_msg_to_smc`, `smu7_send_msg_to_smc_with_parameter`, `smu7_request_smu_load_fw`, `smu7_check_fw_load_finish`, `smu7_upload_smu_firmware_image`, `smu7_init`, `smu7_smu_fini`. `SMU7_SMC_SIZE` bounds firmware upload. `smu7_populate_single_firmware_entry` builds `SMU_DRAMData_TOC` entries from CGS firmware metadata.

Dependencies: relies on CGS firmware discovery, amdgpu BO allocation, SMU message/register macros, and shared ucode IDs/masks. Includes `polaris10_pwrvirus.h` for static power-virus register scripts.

Integration role: ASIC-specific managers like Polaris embed `struct smu7_smumgr` and call these helpers to avoid reimplementing SRAM IO and firmware transport. It is the common plumbing beneath `polaris10_smumgr.c`.

Risks: message senders again return success even when SMU response codes indicate unsupported or failed commands. SRAM copy code is endian/order sensitive and assumes aligned/bounded accesses. Firmware TOC construction differs for VF vs non-VF mode and conditionally strips a 20-byte digest; that path is easy to regress if firmware packaging changes.

Study notes: read `smu7_request_smu_load_fw()` carefully; it shows the exact firmware components the SMU expects, how the TOC is built, and how VF/non-VF mode diverges. `smu7_init()` also determines `hwmgr->avfs_supported` based on hardware presence plus feature mask.
