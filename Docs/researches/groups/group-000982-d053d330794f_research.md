## `sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudiP.h`
Purpose: Gaudi ASIC-private driver header that centralizes hardware topology, address-space/layout constants, feature bitmaps, queue/SOB sizing, and the Gaudi-specific per-device state shared across the driver. It is the bridge between generic `hl_device` infrastructure and Gaudi register-map/firmware/UAPI definitions.

- Important symbols/config:
  - Queue and engine topology: `NUMBER_OF_*_HW_QUEUES`, `NUMBER_OF_COLLECTIVE_QUEUES`, `DMA_NUMBER_OF_CHNLS`, `MME_NUMBER_OF_*`, `QMAN_STREAMS`, `NUM_OF_*_ENGINES`.
  - Memory layout contracts: firmware/MMU reserved DRAM regions (`CPU_FW_IMAGE_ADDR`, `MMU_PAGE_TABLES_ADDR`, `DRAM_DRIVER_END_ADDR`) with a compile-time guard enforcing the 512 MB cap before `DRAM_BASE_ADDR_USER`.
  - Hardware capability bits: `HW_CAP_*`, especially `HW_CAP_MMU`, `HW_CAP_NIC_MASK`, `HW_CAP_TPC_MASK`; these are later used as runtime feature gates.
  - Address conversion helpers: `GAUDI_CPU_PCI_MSB_ADDR`, `GAUDI_PCI_TO_CPU_ADDR`, `GAUDI_CPU_TO_PCI_ADDR` encode the platform’s PCI/CPU address-extension scheme.
  - Collective sync structures: `gaudi_hw_sob_group` and `gaudi_collective_properties` manage reserved SOB groups/monitor masks across QMAN streams.
  - Device-private state: `struct gaudi_device` stores function hooks, queue state, collective bookkeeping, event histograms, initialized-engine bitmap, and MMU cache invalidation PI.
- Dependencies:
  - Pulls in Gaudi-specific packet, async-event, firmware, and register-interface headers plus generic HabanaLabs core types/UAPI.
  - Many macros depend on register-base symbols like `mmDMA*`, `mmSYNC_MNGR*`, `CFG_BASE`, so this header is tightly coupled to generated ASIC register definitions.
- Integration role:
  - Serves as the canonical constants/ABI surface for Gaudi driver `.c` files, including coresight/debug logic via declared entry points `gaudi_debug_coresight`, `gaudi_halt_coresight`, and MMU/security helpers.
  - `hw_cap_initialized` is especially important because later code uses it to decide whether MMU-backed host addresses are valid.
- Risks:
  - Heavy reliance on hard-coded register offsets/base deltas means silicon/register-map drift would break behavior silently.
  - Address-conversion macros mutate arguments in place; misuse on expressions or wrong extension bits would be error-prone.
  - Compile-time sizing checks exist for pending CS and DRAM reservation, but most topology constants have no cross-validation here.
- Study notes:
  - Read this first to understand Gaudi naming, engine counts, and which memory regions are considered driver-owned vs user-visible.
  - Track how `gaudi_device.hw_cap_initialized` and collective SOB structures are consumed in implementation files; they are the main runtime state hooks defined here.

## `sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi_coresight.c`
Purpose: Implements Gaudi coresight/debug configuration for several hardware trace and monitoring blocks: STM, ETF, ETR, FUNNEL, BMON, and SPMU. The file is effectively a register-programming dispatcher for `HL_DEBUG_OP_*` requests.

- Important symbols/config:
  - Static register-base lookup tables `debug_stm_regs`, `debug_etf_regs`, `debug_funnel_regs`, `debug_bmon_regs`, `debug_spmu_regs` map public enum-like indices to ASIC register blocks.
  - `gaudi_coresight_timeout()` wraps `hl_poll_timeout()` and standardizes timeout/error handling using `CORESIGHT_TIMEOUT_USEC` from `gaudiP.h`.
  - `gaudi_config_stm()` programs trace source masks/IDs/frequency and contains a DMA-channel-specific workaround (`SW-2176`) keyed by STM base range.
  - `gaudi_config_etf()` and `gaudi_config_etr()` perform explicit flush/stop handshakes before reconfiguration, then enable sink behavior. `gaudi_config_etr()` also reports final write pointer on disable if an output buffer is supplied.
  - `gaudi_etr_validate_address()` constrains ETR trace buffers to 50-bit addresses and validates them against MMU host aperture, DRAM user region, or SRAM user region; MMU-backed host tracing is only allowed if `HW_CAP_MMU` is initialized.
  - `gaudi_config_bmon()` sets address windows/masks and bandwidth-monitor routing IDs; `gaudi_config_spmu()` enforces 3..6 event selectors on enable and returns counters/overflow/cycle count on disable.
  - `gaudi_debug_coresight()` is the dispatcher for `HL_DEBUG_OP_*`; `gaudi_halt_coresight()` best-effort disables all ETFs and the ETR during teardown.
- Dependencies:
  - Consumes `struct hl_debug_params` and op-specific payloads from the UAPI, Gaudi private state from `gaudiP.h`, and extensive ASIC register/mask definitions from Gaudi include files.
  - Depends on low-level MMIO helpers/macros such as `WREG32`, `RREG32`, `FIELD_PREP`, `lower_32_bits`, and `upper_32_bits`.
- Integration role:
  - This is the visible implementation behind the header’s debug hook. It translates user/debugger requests into direct register writes and flushes with minimal abstraction.
  - The final `RREG32(mmHW_STATE)` read is a deliberate posting barrier to flush all prior configuration writes to hardware.
- Risks:
  - The code is register-offset heavy (`base + literal`) with little symbolic naming for subregisters, so maintenance is fragile and review is difficult.
  - Lookup tables assume exact alignment with enum values like `GAUDI_*_LAST`; bad enum/table sync would misprogram unrelated blocks.
  - `gaudi_config_spmu()` computes `events_num = output_arr_len - 2`; callers must size outputs correctly or get only runtime validation.
  - ETR privilege/security programming changes based on `fw_security_enabled`; mistakes here affect where trace DMA can legally target.
  - `gaudi_halt_coresight()` logs failures but continues, so partial shutdown is possible.
- Study notes:
  - The file is easiest to understand as six independent “block recipes” plus one dispatcher.
  - Pay special attention to enable/disable symmetry and timeout polling points; those are the control-flow gates that protect against hanging trace hardware.
  - The address-validation path for ETR is the main place where this file interacts with broader memory-management state rather than only local register programming.
