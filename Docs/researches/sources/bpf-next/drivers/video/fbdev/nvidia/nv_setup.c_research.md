# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nv_setup.c

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_setup.c`
- Purpose: NVIDIA common setup and detection layer, including VGA accessor wrappers, analog-connection sensing, head selection, VRAM/clock capability discovery, EDID-based monitor detection, and flat-panel/CRTC policy.
- Important symbols: register wrappers `NVWrite*/NVRead*`; connector probe helper `NVIsConnected()`; head switcher `NVSelectHeadRegisters()`; config loaders `nv4GetConfig()`, `nv10GetConfig()`; master setup `NVCommonSetup()`.
- Dependencies: `nv_local.h`, `nv_type.h`, `nv_proto.h`, fb EDID helpers, I2C/OF probe helpers, PCI config access, architecture/chipset flags.
- Integration role: `nvidiafb_probe()` calls `NVCommonSetup()` before mapping framebuffer memory. It populates `struct nvidia_par` with register block pointers, RAM size, crystal clocks, panel traits, chosen CRTC, and monitor specs.
- Risks: output detection is heavily heuristic and chipset-specific; multiple fallbacks can override each other; OF/I2C/analog-sense results are merged with module-force parameters; memory sizing and crystal selection differ across generations and special nForce cases.
- Study notes: this is the best file for understanding how `nvidiafb` decides “CRT vs DFP vs TV” and “which head/CRTC”; pay attention to `FlatPanel == -1` and `CRTCnumber == -1` as “autodetect” sentinels.
