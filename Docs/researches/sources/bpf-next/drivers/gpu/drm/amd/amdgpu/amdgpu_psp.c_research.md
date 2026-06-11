# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_psp.c

Source group: `group-001327-334fdad0dfeb`
Grouped report: `Docs/researches/groups/group-001327-334fdad0dfeb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_psp.c`
- Purpose: main Platform Security Processor orchestration layer. It selects PSP backend ops by MP0 IP version, loads firmware, manages TMR/rings/command buffers, loads Trusted Applications, exposes firmware-update/debug hooks, and handles suspend/resume/reset flows.
- Important symbols: initialization pipeline is `psp_early_init()` -> `psp_sw_init()` -> `psp_hw_init()`/`psp_load_fw()`. Command submission centers on `acquire_psp_cmd_buf()`, `psp_cmd_submit_buf()`, `psp_ring_cmd_submit()`. Firmware loaders include `psp_init_{sriov,sos,ta,cap,toc,asd}_microcode()`, `psp_execute_ip_fw_load()`, `psp_load_non_psp_fw()`, `psp_load_smu_fw()`. TA/session management is via `psp_ta_load/invoke/unload()` plus XGMI/RAS/HDCP/DTM/RAP/securedisplay wrappers.
- Configuration/versioning: behavior is highly ASIC/IP-version specific. `psp_early_init()` switches on `amdgpu_ip_version(MP0_HWIP, 0)` to choose `psp_v*_*_set_psp_funcs`, autoload capability, TMR mode, IFWI/PD update support, and centralized PMFW cstate management. SR-IOV VFs have many bypasses and different microcode paths.
- Dependencies: firmware loader helpers, DRM device lifetime helpers, BO allocation APIs, XGMI/RAS/securedisplay/atom firmware code, PM runtime, TTM VRAM reservation helpers, debugfs/sysfs, and hardware register access macros.
- Integration role: PSP is the secure firmware-loading/control plane for the driver. It brokers loading of non-PSP firmware, secure TAs, topology/security services, IFWI/USB-C PD updates, and some memory-partitioning or perfmon configuration commands.
- Risks: this file is full of cross-subsystem sequencing constraints. TMR setup order changes when PMFW owns DF cstate management; ring buffers/fence buffers must stay coherent; many paths special-case reset/suspend/SR-IOV. Failure handling often logs and continues for optional TAs but hard-fails boot firmware stages.
- Study notes: read in layers: 1) IP-version selection, 2) BO-backed buffers and ring command transport, 3) firmware parsing/loading, 4) TA lifecycles, 5) sysfs/debugfs update paths. The firmware descriptor parsers (`parse_sos_bin_descriptor`, `parse_ta_bin_descriptor`) are the key ABI readers for PSP-packaged binaries.
