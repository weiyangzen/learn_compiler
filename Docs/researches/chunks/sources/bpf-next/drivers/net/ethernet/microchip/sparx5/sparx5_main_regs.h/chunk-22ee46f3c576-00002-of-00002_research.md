## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_main_regs.h`

This chunk is a register-definition header for the Microchip Sparx5/LAN969x Ethernet switch driver. It exposes C preprocessor macros for memory-mapped hardware registers and bitfields, mostly wrapping register-address construction through `__REG(...)` and field packing/extraction through `FIELD_PREP`, `FIELD_GET`, `spx5_field_prep`, and `spx5_field_get`.

Important symbol groups visible here:

- `PCS25G_BR_*` and `PCS5G_BR_*`: 25G/5G BASE-R PCS configuration, signal-detect configuration, scrambler/test-mode controls, data flip bits, loopback, resync, and link-control enable bits.
- `PORT_CONF_*`: hardware mode registers for 5G/10G/25G devices, QSGMII enables, and USGMII configuration. Many fields are marked `SPARX5 ONLY`.
- `PTP_*`: PTP interrupt, domain, current time-of-day, pin configuration, waveform periods, input bounce delay, phase detector, and two-step timestamp FIFO registers. Some timestamp FIFO definitions are marked `LAN969X ONLY`.
- `QFWD_*`, `QRES_*`, `QS_*`, `QSYS_*`, `XQS_*`: forwarding, resource accounting, CPU extraction/injection queues, pause/backpressure thresholds, calendar control, RAM init, queue limits, and statistics.
- `REW_*`: rewrite engine configuration for VLAN tagging, PCP/DEI maps, DSCP remap/update, ES0 control, PTP timestamp controls, and RAM init.
- `VCAP_ES0_*`, `VCAP_ES2_*`, `VCAP_SUPER_*`: VCAP update control, cache data arrays, action/mask/counter stores, core mapping, sticky status, constants, and RAM init.
- `DEVRGMII_*`: LAN969x-only RGMII device/MAC reset, enable, tag, and IFG configuration.

Dependencies are entirely macro-level. This chunk assumes prior definitions of hardware targets like `TARGET_PCS5G_BR`, `TARGET_PORT_CONF`, `TARGET_PTP`, `TARGET_QSYS`, etc.; register metadata arrays in `regs` such as `gaddr`, `gcnt`, `gsize`, `rcnt`, `tsize`, `fsize`, and `fpos`; and register metadata enum constants like `GA_PTP_PTP_CFG`, `FW_QSYS_ATOP_ATOP`, and `FP_PTP_PHAD_CTRL_PHAD_ENA`. Standard Linux bitfield helpers `BIT`, `GENMASK`, `FIELD_PREP`, and `FIELD_GET` are also required.

The integration role is to give driver code stable symbolic names for hardware register offsets and bit layouts, avoiding raw constants at call sites. The `__REG(...)` macro appears to encode target, instance/group/repetition indices, group sizes, register offsets, counts, and word stride. Fixed-width fields use normal Linux bitfield helpers, while variable-width or chip-dependent fields use `regs` metadata plus `spx5_field_*`.

Risks and sharp edges:

- This is generated-looking ABI-facing hardware description code; incorrect bit positions, group sizes, or target offsets can directly misconfigure hardware.
- Some fields are chip-specific (`SPARX5 ONLY`, `LAN969X ONLY`) but are not guarded by preprocessor conditionals in this chunk, so call sites must select them correctly.
- Dynamic masks using `regs->fsize[...]` and `regs->fpos[...]` depend on runtime metadata being initialized correctly for the active SoC.
- Registers with side-effect semantics are present, such as `*_RAM_INIT`, `*_UPDATE_SHOT`, interrupt/status registers, FIFO controls, and timestamp next/valid/overflow bits; read/write ordering matters but is not documented in this chunk.
- The chunk begins mid-definition (`TA_FLIP_GET(x)\`), so the first visible macro is incomplete and should not be studied as a standalone declaration.

Study notes: read this file as a hardware register map, not as executable logic. Group comments like `DEVCPU_PTP:PTP_PINS:PTP_PIN_CFG` identify the hardware block hierarchy. For usage, search call sites by full register prefix, for example `PTP_PTP_PIN_CFG`, `QS_INJ_CTRL`, `VCAP_ES0_CTRL`, or `REW_TAG_CTRL`, then map the driver’s read/modify/write sequence back to these field macros.
