# Research: sources/bpf-next/drivers/accel/habanalabs/common/firmware_if.c

Source group: `group-000979-af2572fc6e9e`
Grouped report: `Docs/researches/groups/group-000979-af2572fc6e9e_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/firmware_if.c`

- Purpose: implements HabanaLabs firmware/CPU-CP interaction layer for boot, runtime control, telemetry, and recovery. It covers both legacy “static” firmware loading and newer COMMS-based “dynamic” loading, plus many CPU-CP packet helpers used after Linux-on-device is active.
- Important symbols:
  - Version parsing/helpers: `hl_fw_version_cmp`, `extract_fw_ver_from_str`, `hl_get_sw_major_minor_subminor`, `hl_get_preboot_major_minor`.
  - Firmware file handling: `hl_request_fw`, `hl_fw_load_fw_to_device`, `hl_fw_copy_fw_to_device`, `hl_fw_copy_msg_to_device`.
  - CPU queue transport: `hl_fw_send_cpu_message` is the core synchronous CPU-CP message path. It allocates from the CPU-accessible DMA pool, submits a BD on the CPU queue, polls `pkt->fence`, decodes FW RC bits, scrubs the queue descriptor, and marks `hdev->device_cpu_disabled` on timeout.
  - Runtime CPU-CP helpers: `hl_fw_unmask_irq[_arr]`, `hl_fw_test_cpu_queue`, `hl_fw_send_soft_reset`, `hl_fw_send_device_activity`, `hl_fw_send_heartbeat`, `hl_fw_cpucp_*` getters for EEPROM, monitor dump, PCIe counters, total energy, PLL info, power, DRAM row info, ASID, security attestation, generic passthrough.
  - Boot/error handling: `fw_report_boot_dev0`, `fw_report_boot_dev1`, `fw_read_errors`, `detect_cpu_boot_status`, `hl_fw_wait_preboot_ready`.
  - Preboot/app handshake: `hl_fw_cpucp_info_get`, `hl_fw_cpucp_handshake`, `hl_fw_read_preboot_status`, `hl_fw_preboot_update_state`, `hl_fw_boot_fit_update_state`, `hl_fw_linux_update_state`.
  - Dynamic COMMS protocol: `hl_fw_dynamic_send_cmd`, `hl_fw_dynamic_wait_for_status`, `hl_fw_dynamic_send_protocol_cmd`, `hl_fw_dynamic_request_descriptor`, `hl_fw_dynamic_read_and_validate_descriptor`, `hl_fw_dynamic_validate_descriptor`, `hl_fw_dynamic_copy_image`, `hl_fw_dynamic_init_cpu`.
  - Static boot path: `hl_fw_static_init_cpu`, `hl_fw_static_read_device_fw_version`.
  - Top-level boot selector: `hl_fw_init_cpu`.
- Configuration/protocol details:
  - `FW_FILE_MAX_SIZE` caps firmware images at 20 MB and sizes must be 4-byte aligned.
  - Dynamic protocol relies on `enum comms_cmd`/`enum comms_sts` string tables and register-based handshakes with explicit `ACK`, optional `OK`, and mandatory clear/NOOP cycles.
  - Descriptor validation checks `HL_COMMS_DESC_MAGIC`, `HL_COMMS_DESC_VER`, CRC32 via `hl_fw_compat_crc32`, and destination SRAM/DRAM bounds via `hl_fw_dynamic_validate_memory_bound`.
  - Boot capability/status bits come from `CPU_BOOT_DEV_STS*` and error bits from `CPU_BOOT_ERR*`, with masking against `hdev->boot_error_status_mask`.
  - PLL index translation depends on `CPU_BOOT_DEV_STS0_DYN_PLL_EN` and `asic_funcs->map_pll_idx_to_fw_idx`.
- Dependencies:
  - Heavy dependence on `struct hl_device`, `struct fw_load_mgr`, `struct asic_fixed_properties`, `struct hl_hw_queue`, and `hdev->asic_funcs`.
  - Uses protocol/layout definitions from `linux/habanalabs/hl_boot_if.h` and `linux/habanalabs/cpucp_if.h` via the shared header.
  - Uses queue and polling helpers declared in `habanalabs.h`: `hl_hw_queue_submit_bd`, `hl_hw_queue_inc_ci_kernel`, `hl_poll_timeout`, `hl_poll_timeout_memory`, `hl_get_pci_memory_region`, `RREG32`, `WREG32`.
  - Requires a working CPU-accessible DMA pool and PCI BAR mappings.
- Integration role:
  - This file is the boundary between common driver code and device firmware. Early boot logic decides static vs dynamic loading from preboot capability registers, then loads boot-fit and Linux images or just interrogates already-running firmware.
  - After boot, the same layer provides the common control plane for power, clocks, telemetry, ECC/monitor data, security attestation, and reset-related commands.
  - It also feeds device state back into `hdev` and `asic_prop`, including firmware version fields, boot status bits, reserved FW memory size, binning masks, GIC interrupt mode, and heartbeat timestamps.
- Risks:
  - Timeout handling in `hl_fw_send_cpu_message` permanently flips `device_cpu_disabled`; callers must tolerate `-EAGAIN` afterward.
  - Dynamic descriptor parsing trusts FW-reported `header.size` enough to allocate/copy a variable-sized buffer; CRC and bounds checks mitigate corruption, but malformed firmware remains a critical path.
  - Address validation uses end-address arithmetic; correctness depends on region metadata being initialized accurately by ASIC code.
  - Version extraction is format-sensitive; unexpected firmware version strings zero version fields and can affect feature gating.
  - Boot error classification intentionally downgrades some conditions to warnings/info; misconfigured `boot_error_status_mask` can hide real failures or block bring-up on benign ones.
  - Static and dynamic paths diverge materially; regressions can affect one boot flow while leaving the other healthy.
- Study notes:
  - Read `hl_fw_dynamic_send_protocol_cmd` first to understand the COMMS state machine.
  - Then trace `hl_fw_dynamic_init_cpu` and `hl_fw_static_init_cpu` as the two boot orchestrators.
  - For runtime packet usage, `hl_fw_send_cpu_message` is the key transport primitive.
  - The file mixes transport, boot policy, and error reporting; separating those concerns mentally helps when debugging.
