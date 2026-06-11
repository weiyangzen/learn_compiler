# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi5_core.h

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi5_core.h`
- Purpose: register definitions and public declarations for the OMAP5 HDMI core IP.
- Important symbols: large block maps for interrupts, sampler, packetizer, frame composer, audio, CSC, I2C master; `struct hdmi_core_vid_config`; `struct csc_table`; exported APIs for configure/EDID/audio/init/dump.
- Dependencies: includes `hdmi.h` for shared HDMI/DSS types.
- Integration role: hardware description layer for `hdmi5_core.c` and any diagnostic code that dumps register state.
- Risks: raw offsets cover many subsystems with no namespace isolation beyond prefixes; packet mode enum exists but current implementation hardcodes 24-bit use.
- Study notes: the frame composer and audio register naming reveals this IP is materially different from HDMI4; many configuration routines in `hdmi5_core.c` are simple direct encodings of these offsets.
