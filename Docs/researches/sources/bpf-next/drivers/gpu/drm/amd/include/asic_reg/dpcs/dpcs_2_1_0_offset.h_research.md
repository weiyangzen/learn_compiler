# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_offset.h

Source group: `group-001469-4f9b092f7099`
Grouped report: `Docs/researches/groups/group-001469-4f9b092f7099_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_offset.h`

Purpose: expanded register-address map for DPCS 2.1.0. Like the 2.0.3 offset file, it is a generated header of `mm...` register indices and `BASE_IDX` constants, but it covers more hardware blocks and more ports.

Important symbols/configuration: instances now span `DPCSTX`/`RDPCSTX` ports `0` through `4`, plus matching `DPCSSYS_CR0` through `CR4`. Compared with 2.0.3, each RDPCSTX block exposes many more registers: `RDPCS_TX_SRAM_CNTL`, `SCRATCH`, `SPARE`, `CNTL2`, DMCU/DPALT control registers, debug registers, `PHY_CNTL15`-`PHY_CNTL17`, fuse registers, and RX load-value registers. TX blocks also add `DEBUG_CONFIG`.

Dependencies: same basic dependency pattern as other ASIC register-map headers: field-mask companions and MMIO access infrastructure elsewhere in the driver.

Integration role: this file is the address backbone for newer ASIC support where the driver must manage more ports and more detailed PHY/DPALT/debug state. The presence of DMCU- and DPALT-related registers shows tighter integration with firmware/mux/orchestration logic than the smaller 2.0.3 map.

Risks: this is not drop-in interchangeable with 2.0.3. Register availability and block size differ materially, so cross-version reuse of init tables or field programming code is risky. The file also mixes addressBlock “base address” comments with macro values that advance in a different numeric stride across ports, so consumers should trust the macros rather than deriving addresses from comment patterns.

Study notes: the layout is strongly templated per port. Once one `RDPCSTXn` block is understood, the others follow the same register order; that makes diffing per-port behavior practical. The `CRn` blocks mirror the per-port `RDPCS_TX_CR_{ADDR,DATA}` registers and are likely useful when tracing indirect PHY programming paths.
