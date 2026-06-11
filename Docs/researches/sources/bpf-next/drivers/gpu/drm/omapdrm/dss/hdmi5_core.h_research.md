# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi5_core.h

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi5_core.h`
Register definitions and minimal type/API declarations for the OMAP5 HDMI core IP. Major content is a large MMIO map for interrupt, sampler, packetizer, frame composer, audio, main controller, CSC, CEC, and I2C master blocks, plus `hdmi_core_vid_config`, `csc_table`, and exported functions. Depends on `hdmi.h` for shared HDMI/DSS types; integration role is to provide the compile-time contract for `hdmi5_core.c` and callers like `hdmi5.c`. Risk/study note: register-level programming is very brittle here, and many macros encode address arithmetic for indexed registers that callers must use carefully.
