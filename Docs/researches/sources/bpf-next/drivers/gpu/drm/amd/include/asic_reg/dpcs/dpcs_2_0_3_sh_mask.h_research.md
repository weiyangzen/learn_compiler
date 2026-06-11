# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_3_sh_mask.h

Source group: `group-001469-4f9b092f7099`
Grouped report: `Docs/researches/groups/group-001469-4f9b092f7099_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_3_sh_mask.h`

Purpose: bitfield catalog for DPCS 2.0.3 registers. Each symbol pair gives a `__SHIFT` and `__MASK` for a register field so higher-level code can compose or decode register values.

Important symbols/configuration: major groups are TX clock/FIFO/PLL/interrupt fields, RDPCSTX FIFO and lane enables, clock gating, interrupt status/mask bits, CR address/data fields, and a large PHY programming surface (`PHY_CNTL0`-`PHY_CNTL14`) covering reset, power, DPALT mode, per-lane TX handshakes, term/invert settings, per-lane rate/width/state, MPLLB fractional/SSC controls, and fuse/load-value registers. The file duplicates these groups for instances `0` and `1`.

Dependencies: intended to pair with matching offset macros and standard register-field helpers. The names are generated to align exactly with register names, so any consumer depends on naming consistency across the offset and mask headers.

Integration role: this is the semantic half of the register interface. Driver code can use these masks to implement hardware bring-up, power sequencing, lane configuration, PLL programming, interrupt handling, and PHY diagnostics without hardcoding literal bit patterns.

Risks: there is visible drift versus the provided 2.0.3 offset header. This mask file includes fields for registers such as `DPCSTX*_DEBUG_CONFIG`, `RDPCS_TX_SRAM_CNTL`, `PHY_FUSE*`, and `PHY_RX_LD_VAL` that do not appear in the visible 2.0.3 offset file. That suggests either a superset generator output or header-version mismatch risk; pairing the wrong offset file with these masks would be unsafe. Also, many bits are status/ack/clear bits next to enables, so incorrect read-modify-write logic could clear latched state or trigger resets.

Study notes: the per-lane packing is highly regular. `PHY_CNTL3` and `PHY_CNTL4` are good anchor points for understanding per-lane enable/disable and electrical settings, while `PHY_CNTL7`-`PHY_CNTL14` hold the MPLLB tuning path.
