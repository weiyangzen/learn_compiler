# Research: sources/bpf-next/sound/soc/ti/omap-mcbsp-st.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/omap-mcbsp-st.c`
Implements McBSP sidetone support: sysfs FIR tap loading, enable/disable state, per-channel gain controls, and ALSA mixer controls for supported ports. `struct omap_mcbsp_st_data` stores sidetone MMIO, optional interface clock handle, tap coefficients, gains, and runtime flags; `omap_mcbsp_st_{start,stop}` tie sidetone activation to McBSP usage, while `omap_mcbsp_st_add_controls()` exposes switch/volume controls for McBSP2/3. Dependencies are private/public McBSP headers, device sysfs, and existing McBSP locking/state. Risks: FIR coefficient writes busy-wait on `ST_COEFFWRDONE`; sysfs parsing is manual and comma-sensitive; only ports 2 and 3 get mixer controls. Study notes: sidetone can exist without being enabled, and actual hardware activation is blocked if `mcbsp->free` indicates the port is not reserved.
