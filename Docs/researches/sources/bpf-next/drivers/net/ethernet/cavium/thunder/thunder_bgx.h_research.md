# Research: sources/bpf-next/drivers/net/ethernet/cavium/thunder/thunder_bgx.h

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/thunder_bgx.h`
Register map and public interface for BGX/RGX MAC blocks.

Important symbols/configuration: device/subsystem IDs, BGX/LMAC sizing constants, DMAC/filter limits, register offsets/bit definitions for CMR/SPU/SMU/GMP blocks, multicast mode flags (`BGX_XCAST_*`), LMAC mode enum, exported control/stat APIs, and `struct bgx_stats`.

Dependencies/integration: included by the BGX implementation and by the NIC side that queries link/MAC state or requests loopback, pause, timestamping, and multicast filter updates.

Risks: this is a hardware contract header; wrong bit definitions or wrong LMAC mode interpretation would break all higher-level link management.

Study notes: use it as the symbolic reference when following `thunder_bgx.c` register programming, especially the split between SMU/SPU (10G-class) and GMP/PCS/GMI (SGMII/RGMII-class) paths.
