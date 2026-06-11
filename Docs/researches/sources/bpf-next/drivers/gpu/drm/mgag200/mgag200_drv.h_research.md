# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_drv.h

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_drv.h`
Purpose: central internal contract for mgag200. Important symbols: MMIO/DAC/VGA access macros (`RREG*`, `WREG*`), driver/version metadata, `struct mgag200_pll_values`, `struct mgag200_crtc_state`, `enum mga_type`, `struct mgag200_device_info`, `struct mgag200_device_funcs`, `struct mga_device`, variant-specific device wrappers, and all shared function prototypes. Dependencies/integration: every mgag200 source in this subset includes it; it also pulls in `mgag200_reg.h` and DRM core types. Risks/study notes: many macros assume a local `mdev` variable exists, and `device_info` flags like `sync_bmc` and `bug_no_startadd` materially alter later modeset behavior.
