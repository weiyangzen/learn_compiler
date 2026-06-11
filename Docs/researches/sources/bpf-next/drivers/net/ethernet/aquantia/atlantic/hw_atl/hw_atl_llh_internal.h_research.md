# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_llh_internal.h

Source group: `group-002393-d1a6661e5084`
Grouped report: `Docs/researches/groups/group-002393-d1a6661e5084_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_llh_internal.h`
- **Purpose:** register/bitfield definition layer. It provides the hardware ABI as preprocessor constants: register addresses, masks, shifts, widths, defaults, and parameterized stride macros for queues/filters/descriptors.
- **Important symbols/config:** visible coverage includes temperature/SMBus/global reset, semaphores, stats counters, interrupt control, RX/TX DMA ring programming, RX/TX packet buffers, RSS, VLAN/L2/L3-L4 filters, checksum/LRO controls, scheduler/rate limiting, MSM indirect register access, PTP clock readout, MDIO interface registers, scratchpads, and firmware semaphore IDs such as `HW_ATL_FW_SM_RAM`/`MDIO`/`RESET1`/`RESET2`.
- **Dependencies/integration:** pure macro header consumed by both `hw_atl_llh.c` and `hw_atl_utils.c`. It is the authoritative source for register layout in this subset, while the `.c` wrappers add runtime context.
- **Risks/study notes:** the file looks generated, but the visible content still shows duplication and naming drift (`HW_ATL_TDM_DCADCPUID_*` vs `HW_ATL_TDM_DCA_DCPUID_*`, repeated aliases, `*_DEFALT` typos, comment/style inconsistencies). Comments occasionally disagree with macros in the visible text, e.g. `HW_ATL_GEN_INTR_STAT_ADR` is commented as `0x000021A0` but defined as `0x000021A4`. Range information exists only in comments, so manual users must enforce bounds themselves.
