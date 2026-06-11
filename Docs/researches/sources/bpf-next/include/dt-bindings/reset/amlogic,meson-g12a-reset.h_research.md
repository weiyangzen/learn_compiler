# Research: sources/bpf-next/include/dt-bindings/reset/amlogic,meson-g12a-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-g12a-reset.h`
Purpose: Meson G12A reset-line IDs grouped by banks. Important symbols: DOS/VIU/VENC/PCIe/USB/DDR/audio/NNA/HDMI/MIPI/GE2D/DEMUX/I2C/UART/SPIFC and many DMC pipeline resets. Dependencies: none. Integration: DTS uses these IDs for the reset controller. Risks/study: the file mixes leaf-IP resets and interconnect/pipeline resets; comments on unsupported variants are absent here, unlike the i.MX reset headers.
