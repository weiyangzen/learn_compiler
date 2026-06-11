# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_d.h

Source group: `group-001466-9e2b26e7a329`
Grouped report: `Docs/researches/groups/group-001466-9e2b26e7a329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_d.h`

- Purpose: this is a pure register map header for AMD DCE 6.0 display hardware. It defines thousands of `#define` constants mapping symbolic register names to numeric addresses/offsets; there is no executable logic, data structure, or validation code.
- Important symbol families: `ix*` names cover smaller indexed/register-port style offsets (`ATTR*`, `CRT*`, `SEQ*`, `GRA*`, many `AZALIA_*` endpoint indices). `mm*` names cover the main MMIO-visible register space, including display/audio/clocking/pipe blocks.
- Major hardware blocks visible in the map: audio/HDMI/DP (`AFMT_*`, `AZALIA_*`, `HDMI_*`, `DP*_DP_*`, `DIG*_AFMT_*`), timing/display controllers (`CRTC*`, `DCP*`, `SCL*`, `LB*`, `FMT*`), GPIO/DDC/HPD/I2C (`DC_GPIO_*`, `DC_I2C_*`, `GENERIC_I2C_*`, `DC_HPD*`), PHY/UNIPHY/AUX (`UNIPHY_*`, `DP_AUX*`, `AUX_*`), clocks/PLLs (`DCCG_*`, `PLL_*`, `PIXCLK*`, `DP_DTO*`), power/debug/test (`*_TEST_DEBUG_*`, `SOFT_RESET`, `PG_*`, `LIGHT_SLEEP_*`).
- Replication pattern: many blocks are instantiated per pipe/link with predictable suffixes `0..5` (`CRTC0..5`, `DCP0..5`, `DIG0..5`, `DP0..5`, `SCL0..5`, `LB0..5`). Generic aliases also exist without an index, usually matching instance 0 addresses.
- Integration role: this header is the address dictionary the DRM AMD display code must use when programming DCE 6.0 hardware. It is ABI/binary-tooling sensitive in the hardware sense: every constant must exactly match silicon documentation, because higher-level code will emit MMIO/indexed register accesses from these values.
- Configuration/organization detail: the tail comment `/* Registers that spilled out of sid.h */` shows this file also carries overflow/compatibility definitions for late-added line-buffer/scaler/arbitration registers, including both generic and per-instance aliases.
- Dependencies visible from the file: only the include guard `DCE_6_0_D_H`; otherwise it is standalone. The file does not define bitfields, masks, helper macros, or accessors, so any caller must supply its own read/write primitives and field encoding/decoding.
- Risks: wrong-family use is easy because many generic names alias only one instance while indexed variants target all pipes; duplicate numeric values under different names are common; some names differ only slightly (`*_INDEX` vs `*_DATA`, `*_CONTROL` vs `*_CNTL`), which makes copy/paste programming bugs plausible.
- Additional risk: this header is mechanically large and appears generated or derived from hardware specs, so manual edits are dangerous. Small address mistakes would compile cleanly and fail only as runtime hardware misprogramming.
- Study notes: read by subsystem. Start with one pipeline end-to-end: `GRPH/OVL` source -> `INPUT_CSC`/gamma -> `SCL` -> `FMT` -> `CRTC` -> `DIG/HDMI/DP` -> `AUX/HPD/I2C`. Also note naming conventions: `*_CONTROL`/`*_CNTL` are control registers, `*_STATUS` are readback, `*_DEBUG`/`*_TEST_DEBUG_*` are observability hooks, and per-instance address ranges often move in fixed blocks.
