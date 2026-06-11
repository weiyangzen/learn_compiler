# Research: sources/bpf-next/include/dt-bindings/clock/spacemit,k3-clocks.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/spacemit,k3-clocks.h`
Purpose: K3-generation SpacemiT clock ID catalog, broader than K1 and split by APBS/MPMU/APBC/APMU/DCIU domains. Important symbols: eight PLL roots plus many fractional/divided outputs, richer I2S sysclk selection/divider IDs, expanded UART/PWM/SPI/I2S/CAN APBC clocks, and APMU display/PCIe/EMAC/camera domains. Dependencies/integration: DT nodes must bind to the correct provider domain; names encode ownership such as `CLK_APBC_*` and `CLK_APMU_*`. Risks/study: flat numeric ranges restart per domain, so provider identity is part of the ABI; study the strong naming convention because it is the only guard against cross-domain misuse.
