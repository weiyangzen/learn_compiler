# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c`
- Purpose: binds DCN3.1.4 register headers to the generic DCN31 register-table shape and adds one firmware-capability check.
- Important symbols/configuration: `dmub_srv_dcn314_regs` is built from `dcn_3_1_4_offset.h` and `dcn_3_1_4_sh_mask.h`; hard-coded `DCN_BASE__INST0_SEG*` constants define MMIO segment bases. `dmub_dcn314_is_psrsu_supported()` gates PSR-SU on `fw_version >= DMUB_FW_VERSION(8, 0, 16)`.
- Dependencies/integration/risk/study notes: integrates into `dmub_srv_hw_setup()` for `DMUB_ASIC_DCN314`; behavior otherwise reuses DCN31 functions. Risk is firmware-version coupling: driver capability is enabled purely by a version threshold, with no register or runtime handshake.
