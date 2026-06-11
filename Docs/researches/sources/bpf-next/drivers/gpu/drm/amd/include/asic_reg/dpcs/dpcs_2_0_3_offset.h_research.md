# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_3_offset.h

Source group: `group-001469-4f9b092f7099`
Grouped report: `Docs/researches/groups/group-001469-4f9b092f7099_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_3_offset.h`

Purpose: register-address map for DPCS 2.0.3 blocks used by AMD DRM/DC code to reach DPCSTX and RDPCSTX hardware registers. It is purely declarative: `#define` macros for register indices plus `BASE_IDX` metadata.

Important symbols/configuration: the file exposes two instances only, `0` and `1`, each split into a TX block (`mmDPCSTX{0,1}_...`) and a receive/PHY-side block (`mmRDPCSTX{0,1}_...`). TX-side coverage is small and focused on clock, TX control, CBUS, interrupt control, and PLL update address/data. RDPCSTX adds control, clock, interrupt, CR addr/data, scratch, and `PHY_CNTL0` through `PHY_CNTL14`.

Dependencies: consumers need matching field-definition headers to interpret bit positions, plus whatever MMIO access helpers the surrounding driver uses. By itself this file does not describe field layout or semantics.

Integration role: this is low-level ABI-like glue between ASIC-specific register programming sequences and common display driver code. The repeated naming pattern makes it likely that higher layers select an instance number and then use the corresponding macro family.

Risks: the data is version-specific and instance-specific; using the wrong DPCS version or mixing `TX` and `RDPCSTX` address families would silently target the wrong register. The file also exposes only a subset of blocks visible in newer revisions, so porting code across versions needs care.

Study notes: the structure is regular. Port 1 is the same shape as port 0 with shifted register values, and the RDPCSTX PHY register range is contiguous, which is useful when tracing init sequences.
