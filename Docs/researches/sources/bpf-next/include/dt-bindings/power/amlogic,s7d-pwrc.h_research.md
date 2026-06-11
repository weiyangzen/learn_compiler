# Research: sources/bpf-next/include/dt-bindings/power/amlogic,s7d-pwrc.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/amlogic,s7d-pwrc.h`
Purpose: Amlogic S7D power-domain IDs. Important symbols: codec/HEVC/VDEC, USB, storage, GE2D, AMFC, Ethernet, AUCPU, audio, SRAMA, DMC0/1, DDR. Dependencies: none. Integration: DTS uses these IDs with the S7D power controller. Risks/study: name `PWRC_S7D_SSD_EMMC_C_ID` looks like a probable storage-block naming quirk; ABI still follows the numeric ID.
