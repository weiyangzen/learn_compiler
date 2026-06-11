## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`

This chunk is the tail of a generated AMD DCE 10.0 register-definition header. It contains only `#define` constants mapping symbolic register names to numeric offsets, so its purpose is to provide the display driver’s low-level MMIO and indexed-register address vocabulary for this ASIC family.

Important symbol groups visible here:
- `mmBPHYC_PLL*`, `mmPLL_*`, `mmVGA*_PPLL_*`, `mmUNIPHY_*`: clocking/PHY register banks for display PLLs and UNIPHY transmit blocks, with repeated per-instance aliases like `BPHYC_PLL0/1/2` and `BPHYC_UNIPHY0..6`.
- `mmDPG_*`, `mmDMIF_PG*_*`: display pipe/DMIF power-gating and arbitration registers, replicated across pipe instances.
- `mmAZALIA_*`, `ixAZALIA_*`, `mmAZF0STREAM*_*`, `mmAZF0ENDPOINT*_*`: HD-audio/Azalia controller, codec endpoint, stream, CRC, sink-info, and immediate-command register/index spaces.
- `mmBLND*_*`: blender block control/debug/update registers for multiple display pipelines.
- `mmWB_*`, `mmCNV_*`: writeback/conversion block control, CSC, CRC, and debug registers.
- `mmDCFE*_*`, `mmDCFEV_*`: frontend clock/reset/debug and memory-power control.
- `mmHPD*_*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`: hotplug-detect and display I2C/DDC infrastructure.
- `mmXDMA_*`: XDMA global, master-pipe, and slave-channel control/status registers.

Dependencies and integration role:
- This header is effectively a hardware ABI layer for AMD display code: other driver sources will include it and pair these offsets with MMIO access helpers.
- It likely works alongside companion headers that define field masks/shifts for the same registers; this file only supplies base addresses.
- Repeated aliases show the driver can program either a generic register name or a per-instance form depending on pipe/PLL/endpoint selection logic.

Risks and maintenance concerns:
- Many names intentionally share the same numeric offset (`mmGLOBAL_CAPABILITIES`, `mmMINOR_VERSION`, `mmMAJOR_VERSION`; `mmCORB_*`; `mmIMMEDIATE_COMMAND_*`), so misuse is easy if the access path or register interpretation is wrong.
- The header has no type safety, grouping metadata, or comments; correctness depends entirely on callers choosing the right symbol family and instance.
- Per-instance blocks are highly regular but not identical across all domains, so loop/index code in callers must not assume uniform spacing without checking.
- `ixAZALIA_*` values look like indexed indirect codec/endpoint selectors rather than plain MMIO addresses; confusing `mm*` and `ix*` spaces would be a high-risk bug.

Study notes:
- Read symbol prefixes as structure: `mm` for direct register offsets, `ix` for indexed sub-register/verb-style spaces, block prefixes like `BLND`, `DCFE`, `AZALIA`, `XDMA` for functional ownership.
- The repeated alias pattern is the main navigational aid in this file; understanding one instance usually generalizes to the others.
- Because this is a partial chunk from the file tail, it is best studied together with the corresponding bitfield header and the call sites that read/write these constants.
