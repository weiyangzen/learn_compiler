# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_csr.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_csr.h`
- Purpose: exhaustive NITROX CSR offset map plus union overlays for many hardware registers.
- Important symbols/config: block-wide address macros for EMU/UCD/AQM/NPS/POM/BMI/EFL/BMO/LBC/PEM, and many endian-conditional unions such as `aqmq_*`, `nps_pkt_*`, `emu_*`, `lbc_*`, `rst_boot`, `fus_dat1`.
- Dependencies/integration/risk: consumed heavily by `nitrox_hal.c` and `nitrox_isr.c`. This is highly ABI-sensitive; wrong bitfield interpretation or stale offsets would misconfigure the device globally, so it should be read as hardware specification encoded in C.
