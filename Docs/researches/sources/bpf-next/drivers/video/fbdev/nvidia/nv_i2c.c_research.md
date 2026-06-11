# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nv_i2c.c

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_i2c.c`
- Purpose: software-bitbanged I2C/DDC support for NVIDIA outputs, mainly for EDID retrieval.
- Important symbols: GPIO line handlers `nvidia_gpio_setscl/setsda/getscl/getsda`, bus registration `nvidia_setup_i2c_bus()`, exported lifecycle `nvidia_create_i2c_busses()` / `nvidia_delete_i2c_busses()`, EDID path `nvidia_probe_i2c_connector()`.
- Dependencies: `i2c-algo-bit`, NVIDIA CRTC register helpers `NVReadCrtc`/`NVWriteCrtc`, fb EDID helpers `fb_ddc_read()` and `fb_firmware_edid()`, per-channel storage `struct nvidia_i2c_chan`.
- Integration role: `NVCommonSetup()` creates three logical buses and uses connectors 1/2 for monitor detection; firmware EDID is used as a fallback for connector 1.
- Risks: hard-coded DDC register bases and optional `reverse_i2c` swapping are board-specific heuristics; bus registration failure just nulls `chan->par`; EDID probing is best-effort and can silently fall back to OF or hardware heuristics elsewhere.
- Study notes: connector numbering is 1-based externally but array-backed internally; bus `#2` uses base `0x50` and no class, suggesting a nonstandard path worth checking if debugging detection issues.
