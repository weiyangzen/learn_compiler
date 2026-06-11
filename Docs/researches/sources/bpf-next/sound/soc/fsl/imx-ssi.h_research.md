# Research: sources/bpf-next/sound/soc/fsl/imx-ssi.h

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-ssi.h`
- Purpose: register and bitfield header for the i.MX SSI controller plus the `struct imx_ssi` software state shared with PCM backends.
- Important symbols: SSI register offsets/bit definitions, divider helpers (`SSI_STCCR_*`, `SSI_SRCCR_*`), FIFO bits, `DRV_NAME`, and `struct imx_ssi` fields for clocks, DMA params, and optional FIQ plumbing.
- Dependencies/integration: consumed by SSI implementation and FIQ PCM code; pulls in DMAengine and `imx-pcm.h`.
- Risks/study notes: this is hardware-programming ABI similar to `fsl_xcvr.h`; multiple helper macros encode bit positions directly, so call sites must match exact register semantics.
