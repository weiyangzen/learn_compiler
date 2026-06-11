# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ierb.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ierb.c`
- Purpose: platform driver for the Integrated Endpoint Register Block, used as persistent pre-boot configuration for shared FIFO settings that PF drivers inherit after FLR.
- Important symbols/configuration: `enetc_ierb_register_pf()` computes and programs TX byte credit, TX allocation, and RX credit using `ENETC_MAC_MAXFRM_SIZE`; `enetc_ierb_probe()` sets free buffer depletion threshold (`ENETC_RESERVED_FOR_ICM`) and publishes driver data.
- Dependencies/integration: PF probe in `enetc_pf.c` optionally registers with this driver via DT lookup; uses `enetc_pf_to_port()` and IERB-specific offsets, but otherwise stays separate from the main PCI netdev logic.
- Risks/study notes: behavior is board/platform dependent and assumes pre-boot ownership semantics; if the platform driver is absent or DT is stale, PF probe continues with only a warning; formulas are documented inline and are important for jumbo frame safety and intelligent-drop behavior.
