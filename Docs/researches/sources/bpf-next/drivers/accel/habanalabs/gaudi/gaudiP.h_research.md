# Research: sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudiP.h

Source group: `group-000982-d053d330794f`
Grouped report: `Docs/researches/groups/group-000982-d053d330794f_research.md`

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
