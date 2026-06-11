# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_dsi.c

Source group: `group-001819-f5ae85451402`
Grouped report: `Docs/researches/groups/group-001819-f5ae85451402_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_dsi.c`
- **Purpose:** Implements DSI host + encoder/bridge support for VC4 DSI0/DSI1, including packet transfer, PHY timing/power sequencing, panel/bridge attachment, IRQ handling, and a BCM2835 DSI1 DMA-register-write workaround.
- **Important symbols/config:** `struct vc4_dsi_variant` captures port number, optional broken-AXI workaround, and debugfs register tables. `vc4_dsi_bridge_pre_enable()` is the core hardware bring-up path: runtime PM, clocks, reset, AFE/PHY timing registers, ULPS exit, DISP configuration. `vc4_dsi_host_transfer()` builds MIPI packets, splits long payloads between command FIFO and pixel FIFO, waits on IRQ-backed completion, and reads back responses.
- **Dependencies:** DRM bridge/MIPI DSI host APIs, runtime PM, three clocks (`escape`, `phy`, `pixel`), DMA engine for the DSI1 workaround, and DT-provided downstream panel/bridge via `drmm_of_get_bridge()`.
- **Integration role:** Bridges the DRM display pipeline to MIPI DSI panels. It registers a MIPI host at probe time, then only joins the DRM component graph after a DSI peripheral attaches. It also exports derived PHY clocks to CPRMAN consumers.
- **Risks:** This is hardware-sequencing-heavy code with many timeouts and port-specific branches. `vc4_dsi_host_attach()` logs unsupported formats/non-video mode but returns `0`, which looks risky because attach can appear successful. IRQ/completion/reset behavior around failed transfers is also delicate.
- **Study notes:** Split the file into three concerns: register/PHY definitions, bridge enable/disable flow, and MIPI command transfer path. The BCM2835 DSI1 DMA-write workaround is an important special case to remember.
