# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpio_phy.c

Source group: `group-001659-8e3485372030`
Grouped report: `Docs/researches/groups/group-001659-8e3485372030_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpio_phy.c`
- Purpose: platform-specific DPIO PHY control for Valleyview, Cherryview, Broxton, and Gemini Lake display PHYs. It handles port-to-PHY/channel mapping, PHY power/reset sequencing, signal level programming, lane optimization, and VLV/CHV-sideband PHY setup around PLL/encoder enable.
- Important symbols/configuration: `struct bxt_dpio_phy_info`, `bxt_dpio_phy_info[]`, `glk_dpio_phy_info[]` define PHY topology, shared RCOMP source, power-on bits, and reset delays. `bxt_port_to_phy_channel()` is the central topology lookup. `_bxt_dpio_phy_init()` and `bxt_dpio_phy_verify_state()` encode the Broxton/GLK bring-up recipe. `chv_*` and `vlv_*` functions program CHV/VLV PCS/TX/PLL-adjacent registers via sideband.
- Dependencies: Broxton/GLK paths use direct display register access through `intel_de_read/write/rmw()` and BXT register macros; VLV/CHV paths use `vlv_dpio_get()/read()/write()/put()` from IOSF sideband support. Signal programming depends on `intel_ddi_buf_trans`, `intel_ddi_level()`, `intel_dp_unused_lane_mask()`, and encoder/CRTC state.
- Integration role: this file is the PHY-side companion to DPLL code. `intel_dpll_mgr.c` uses `bxt_port_to_phy_channel()` for BXT PLL programming, while encoder enable paths call the CHV/VLV pre-PLL/pre-encoder helpers and signal-level setters here.
- Risks: sequencing is hardware-sensitive and full of magic constants; several paths rely on fixed delays/polls and shared calibration (`rcomp_phy`) copying. Error handling is mostly warnings/debug logs, and failed topology lookup falls back to `DPIO_PHY0/CH0`, which is safe for continuation but risky for diagnosis. State verification depends on `display->state.bxt_phy_grc` being kept coherent.
- Study notes: keep the mapping model straight. On VLV/CHV, PLL/common lane tracks the pipe and PCS/TX tracks the port; on BXT/GLK, the PHY channel tracks the port. Also note the split between group-register writes for all lanes and per-lane reads used for verification.
