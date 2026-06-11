# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_0_offset.h

Source group: `group-001548-57ce5d65e466`
Grouped report: `Docs/researches/groups/group-001548-57ce5d65e466_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_0_offset.h`
Purpose: SMUIO 11.0.0 register offset map for a newer generation, with a much broader surface than 10.0.2.

Important symbols/configuration: the main `smuio_smuio_SmuSmuioDec` block includes `mmSMUSVI0_TEL_PLANE0`, `mmSMUIO_MCM_CONFIG`, two large `CKSVII2C` controller register banks (`CKSVII2C_*` and `CKSVII2C1_*`), reset/power registers, a large ROM control/data window (`mmROM_*`, `mmROM_SW_DATA_1`..`64`), GPIO/pinstrap/SMIO interrupt and pad-control registers, and PCC/GPIO select registers. A second `smuio_pwr` block at base `0x5a800` repeats power-oriented registers like `IP_DISCOVERY_VERSION`, PWROK/TSC state, scratch registers, and display/IH timer control with `BASE_IDX 1`.

Dependencies and integration role: this is the address side of the SMUIO 11.0.0 hardware interface and would normally be paired with a same-version mask header plus register access helpers. The duplicated names across decode blocks make the `BASE_IDX` part of the effective register identity.

Risks: same symbolic register names appear in different blocks (`mmIP_DISCOVERY_VERSION`, scratch registers, timer controls), so callers must respect both block context and `BASE_IDX`. The header is large and index-heavy, especially the two I2C banks and 64-word ROM software data aperture, which makes off-by-one and wrong-bank mistakes plausible.

Study notes: compared with 10.0.2, this version adds substantial I2C, ROM, and GPIO/SMIO plumbing. Study it by functional cluster: I2C, ROM, GPIO/pad/interrupt, then the separate power decode block.
