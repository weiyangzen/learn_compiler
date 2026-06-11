# Research: sources/bpf-next/drivers/gpu/drm/bridge/nxp-ptn3460.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/nxp-ptn3460.c`
- Purpose: NXP PTN3460 eDP-to-LVDS bridge driver with EDID emulation support and optional connector creation.
- Important symbols/config: `struct ptn3460_bridge` stores I2C client, downstream panel bridge, powerdown/reset GPIOs, `edid_emulation` selector, and a local connector. Registers `0x84/0x85` control EDID emulation/SRAM loading.
- Core flow: probe gets the downstream bridge, power/reset GPIOs, reads `edid-emulation` from DT, sets bridge ops/type, and adds the bridge. `pre_enable()` powers and resets the bridge, waits for the datasheet startup window, and selects the EDID image. EDID reads use raw I2C reads from address `0x0`.
- Dependencies/integration: raw I2C send/recv, DRM bridge plus optional DRM connector, OF property `edid-emulation`.
- Risks: EDID support is only for a single 128-byte block via `drm_edid_alloc()`, so no extension handling is visible here. Connector uses HPD polling, but no actual hardware HPD handling is implemented. The power-on path reads EDID by temporarily enabling the bridge if it was off.
- Study notes: the driver’s unique feature is selecting among firmware-provided EDID images rather than reading sink EDID over DDC.
