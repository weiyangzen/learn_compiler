# Research: sources/bpf-next/drivers/net/ethernet/sfc/nic.c

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/nic.c`
- Purpose: generic NIC utility code: coherent buffer allocation, interrupt hookup/teardown, register-dump support, and stats-buffer copying/conversion helpers.
- Important symbols: `efx_nic_init_interrupt()` switches between legacy and MSI/MSI-X flows and optionally sets up `rx_cpu_rmap`; `efx_nic_get_regs_len()/get_regs()` walk static register/register-table descriptors keyed by hardware revision; `efx_nic_copy_stats()` validates generation counters around DMA-updated stats.
- Dependencies/integration/risk/study: depends on the `efx_nic_type` IRQ and event callbacks plus architecture register definitions from `ef10_regs.h`. Risks include partial interrupt setup rollback complexity and register-table step assumptions (`4/16/32` only). Study this as common infrastructure reused by higher-level control and ethtool paths.
