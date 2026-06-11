# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-prv.h

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-prv.h`
- Purpose: private IPUv3 core header defining register offsets/bitfields, the top-level `ipu_soc` object, lightweight accessors, and init/exit APIs for IPU subblocks.
- Important symbols: common/IPU register offsets (`IPU_CM_*`, `IPU_CONF`, flow-control registers), IDMAC register macros, `enum ipu_modules` feature-enable bits, `struct ipuv3_channel`, and `struct ipu_soc` with MMIO bases, clock, IRQ/domain state, and pointers to submodule-private objects.
- Dependencies: Linux MMIO/device/clk/platform headers plus public IPU API `<video/imx-ipu-v3.h>`. Other IPU compilation units depend on these shared definitions.
- Integration role: central glue layer for CSI/IC/VDI/DI/DMFC/DP/DC/CPMEM/SMFC/PRE/PRG components; exported prototypes show the subsystem is split across per-block drivers, all hanging off `ipu_soc`.
- Risks: macro-heavy register definitions rely on correct channel numbering and offset math; `ipu_soc` holds many optional submodule pointers, so init/teardown ordering matters. `ipu_idmac_read/write` are raw MMIO helpers with no extra validation.
- Study notes: map `enum ipu_modules` bits to actual hardware blocks, then trace each `*_init` implementation to understand ownership of the `ipu_soc` members.
