## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_3_offset.h`

Purpose: register-address map for DPCS 2.0.3 blocks used by AMD DRM/DC code to reach DPCSTX and RDPCSTX hardware registers. It is purely declarative: `#define` macros for register indices plus `BASE_IDX` metadata.

Important symbols/configuration: the file exposes two instances only, `0` and `1`, each split into a TX block (`mmDPCSTX{0,1}_...`) and a receive/PHY-side block (`mmRDPCSTX{0,1}_...`). TX-side coverage is small and focused on clock, TX control, CBUS, interrupt control, and PLL update address/data. RDPCSTX adds control, clock, interrupt, CR addr/data, scratch, and `PHY_CNTL0` through `PHY_CNTL14`.

Dependencies: consumers need matching field-definition headers to interpret bit positions, plus whatever MMIO access helpers the surrounding driver uses. By itself this file does not describe field layout or semantics.

Integration role: this is low-level ABI-like glue between ASIC-specific register programming sequences and common display driver code. The repeated naming pattern makes it likely that higher layers select an instance number and then use the corresponding macro family.

Risks: the data is version-specific and instance-specific; using the wrong DPCS version or mixing `TX` and `RDPCSTX` address families would silently target the wrong register. The file also exposes only a subset of blocks visible in newer revisions, so porting code across versions needs care.

Study notes: the structure is regular. Port 1 is the same shape as port 0 with shifted register values, and the RDPCSTX PHY register range is contiguous, which is useful when tracing init sequences.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_3_sh_mask.h`

Purpose: bitfield catalog for DPCS 2.0.3 registers. Each symbol pair gives a `__SHIFT` and `__MASK` for a register field so higher-level code can compose or decode register values.

Important symbols/configuration: major groups are TX clock/FIFO/PLL/interrupt fields, RDPCSTX FIFO and lane enables, clock gating, interrupt status/mask bits, CR address/data fields, and a large PHY programming surface (`PHY_CNTL0`-`PHY_CNTL14`) covering reset, power, DPALT mode, per-lane TX handshakes, term/invert settings, per-lane rate/width/state, MPLLB fractional/SSC controls, and fuse/load-value registers. The file duplicates these groups for instances `0` and `1`.

Dependencies: intended to pair with matching offset macros and standard register-field helpers. The names are generated to align exactly with register names, so any consumer depends on naming consistency across the offset and mask headers.

Integration role: this is the semantic half of the register interface. Driver code can use these masks to implement hardware bring-up, power sequencing, lane configuration, PLL programming, interrupt handling, and PHY diagnostics without hardcoding literal bit patterns.

Risks: there is visible drift versus the provided 2.0.3 offset header. This mask file includes fields for registers such as `DPCSTX*_DEBUG_CONFIG`, `RDPCS_TX_SRAM_CNTL`, `PHY_FUSE*`, and `PHY_RX_LD_VAL` that do not appear in the visible 2.0.3 offset file. That suggests either a superset generator output or header-version mismatch risk; pairing the wrong offset file with these masks would be unsafe. Also, many bits are status/ack/clear bits next to enables, so incorrect read-modify-write logic could clear latched state or trigger resets.

Study notes: the per-lane packing is highly regular. `PHY_CNTL3` and `PHY_CNTL4` are good anchor points for understanding per-lane enable/disable and electrical settings, while `PHY_CNTL7`-`PHY_CNTL14` hold the MPLLB tuning path.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_offset.h`

Purpose: expanded register-address map for DPCS 2.1.0. Like the 2.0.3 offset file, it is a generated header of `mm...` register indices and `BASE_IDX` constants, but it covers more hardware blocks and more ports.

Important symbols/configuration: instances now span `DPCSTX`/`RDPCSTX` ports `0` through `4`, plus matching `DPCSSYS_CR0` through `CR4`. Compared with 2.0.3, each RDPCSTX block exposes many more registers: `RDPCS_TX_SRAM_CNTL`, `SCRATCH`, `SPARE`, `CNTL2`, DMCU/DPALT control registers, debug registers, `PHY_CNTL15`-`PHY_CNTL17`, fuse registers, and RX load-value registers. TX blocks also add `DEBUG_CONFIG`.

Dependencies: same basic dependency pattern as other ASIC register-map headers: field-mask companions and MMIO access infrastructure elsewhere in the driver.

Integration role: this file is the address backbone for newer ASIC support where the driver must manage more ports and more detailed PHY/DPALT/debug state. The presence of DMCU- and DPALT-related registers shows tighter integration with firmware/mux/orchestration logic than the smaller 2.0.3 map.

Risks: this is not drop-in interchangeable with 2.0.3. Register availability and block size differ materially, so cross-version reuse of init tables or field programming code is risky. The file also mixes addressBlock “base address” comments with macro values that advance in a different numeric stride across ports, so consumers should trust the macros rather than deriving addresses from comment patterns.

Study notes: the layout is strongly templated per port. Once one `RDPCSTXn` block is understood, the others follow the same register order; that makes diffing per-port behavior practical. The `CRn` blocks mirror the per-port `RDPCS_TX_CR_{ADDR,DATA}` registers and are likely useful when tracing indirect PHY programming paths.
