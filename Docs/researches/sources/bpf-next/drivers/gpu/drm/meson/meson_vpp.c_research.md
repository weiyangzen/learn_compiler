# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_vpp.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_vpp.c`
Purpose: initializes the Meson VPP post-processing block, muxes VIU output into ENCL/ENCI/ENCP, and loads scaler filter coefficients. Important symbols: `meson_vpp_setup_mux()`, coefficient tables for OSD and VD scaling, internal writers for horizontal/vertical coefficient RAM, and `meson_vpp_init()`. Dependencies/integration: used by VENC and display path setup; writes VPP/VIU/Dolby-related registers and branches on SoC compatibility. Risks/study notes: most behavior is default hardware bring-up with magic constants; G12A vs non-G12A init differs; scaler/filter tables are ABI-relevant data, not derived at runtime.
