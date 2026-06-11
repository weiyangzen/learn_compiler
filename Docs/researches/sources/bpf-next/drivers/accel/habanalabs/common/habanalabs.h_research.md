# Research: sources/bpf-next/drivers/accel/habanalabs/common/habanalabs.h

Source group: `group-000979-af2572fc6e9e`
Grouped report: `Docs/researches/groups/group-000979-af2572fc6e9e_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/habanalabs.h`

- Purpose: central private driver header for HabanaLabs common code. It defines device-wide constants, memory/queue/MMU abstractions, firmware loader state, core driver objects, ASIC callback interface, polling/register macros, and function prototypes shared across the driver.
- Important symbols/configuration:
  - Global timing/config constants: `HL_CPUCP_INFO_TIMEOUT_USEC`, `HL_FW_STATUS_POLL_INTERVAL_USEC`, `HL_EQ_LENGTH`, `HL_CPU_ACCESSIBLE_MEM_SIZE`, reset flags such as `HL_DRV_RESET_*`.
  - Register access and polling macros: `RREG32`, `WREG32`, `hl_poll_timeout`, `hl_poll_timeout_memory`, plus range helpers like `hl_mem_area_inside_range`.
  - Firmware loading types:
    - `enum hl_fw_component` and `enum hl_fw_types`.
    - `struct static_fw_load_mgr`, `struct dynamic_fw_load_mgr`, `struct pre_fw_load_props`, `struct fw_image_props`, `struct fw_load_mgr`.
    - `struct fw_response` for COMMS replies.
  - PCI memory mapping model:
    - `enum pci_region`, `struct pci_mem_region`, `enum hl_pci_match_mode`, inbound/outbound PCI region structs.
  - Queue/event structures:
    - `struct hl_hw_queue`, `struct hl_cq`, `struct hl_eq`, plus sync-stream support in `struct hl_sync_stream_properties`.
  - Firmware-visible immutable device state in `struct asic_fixed_properties`, including boot status snapshots, MMU/DRAM layout, queue properties, sensor info, reserved FW memory, interrupt model, and feature flags such as `dynamic_fw_load`, `supports_advanced_cpucp_rc`, `support_dynamic_resereved_fw_size`.
  - ASIC abstraction in `struct hl_asic_funcs`, which is the major extension point for per-ASIC implementations. Firmware-related hooks include `send_cpu_message`, `load_firmware_to_device`, `load_boot_fit_to_device`, `map_pll_idx_to_fw_idx`, `init_firmware_preload_params`, `init_firmware_loader`, `get_msi_info`, `set_dram_properties`, `set_binning_masks`.
  - Core device object: `struct hl_device`, which aggregates firmware loader state, BAR mappings, queues, MMU state, debugfs, reset state, binning/version fields, CPU queue/DMA pool, and bring-up/test toggles like `fw_components`, `cpu_queues_enable`, `pldm`, `bmc_enable`.
- Dependencies:
  - Includes user/kernel ABI and hardware protocol headers: `cpucp_if.h`, `qman_if.h`, `mmu_general.h`, `uapi/drm/habanalabs_accel.h`, plus DRM and Linux kernel facilities.
  - Depends on many externally defined protocol structs and enums, especially CPU-CP packet types and boot-status bits consumed by `firmware_if.c`.
  - Serves as the declaration hub for common C files; many prototypes correspond directly to implementations in `firmware_if.c`, queue/MMU code, PCI code, IOCTL paths, and error handling.
- Integration role:
  - This header is the glue layer that lets common code call into ASIC-specific implementations while sharing one set of device, queue, MMU, and firmware-loading abstractions.
  - The firmware interface file uses this header extensively for state storage (`hl_device`, `asic_fixed_properties`, `fw_load_mgr`), hardware access (`RREG32`/`WREG32`), queue submission, DMA pool operations, and boot/runtime function declarations.
  - It also defines the internal object model for the rest of the driver: contexts, command submissions, fences, debug infrastructure, memory manager, and reset/error bookkeeping.
- Risks:
  - `struct hl_device` and `struct asic_fixed_properties` are very large, multi-domain state carriers; subtle field coupling is easy, especially across reset/boot stages.
  - Numerous feature booleans and status snapshots imply version- and ASIC-dependent behavior; missing initialization in any ASIC hook can cause misdetected capabilities.
  - Polling macros encapsulate memory/register ordering and timeout semantics; misuse or incorrect address type assumptions can cause hard-to-debug hangs.
  - The `hl_asic_funcs` surface area is wide; partial ASIC implementations can compile but fail at runtime if common code assumes hooks exist.
  - ABI-relevant shared-memory/protocol structs are referenced from external headers; layout drift between driver and firmware would be critical.
- Study notes:
  - Start with `struct hl_device`, `struct asic_fixed_properties`, and `struct hl_asic_funcs`; they explain most cross-file control flow.
  - For firmware bring-up, pair `fw_load_mgr` types here with the dynamic/static logic in `firmware_if.c`.
  - For CPU messaging, the queue constants, DMA-pool fields, and polling macros here are as important as the C implementation.
