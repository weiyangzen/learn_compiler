# Research: sources/bpf-next/drivers/net/ethernet/sfc/nic.h

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/nic.h`
- Purpose: hardware-family-specific declarations layered above the generic NIC headers.
- Important symbols: PHY type enum, EF10 statistics enum (`EF10_STAT_*`), and `struct efx_ef10_nic_data`, which holds MCDI buffer state, VI/PIO allocation state, firmware capability/workaround flags, SR-IOV/VLAN/tunnel bookkeeping, and licensed-feature bits.
- Integration/risk/study: this header is the visible per-architecture extension point used by EF10/X4 code. It is layout-sensitive for any code casting `efx->nic_data` to `struct efx_ef10_nic_data`; study it to understand what generic code expects hardware-specific layers to cache.
