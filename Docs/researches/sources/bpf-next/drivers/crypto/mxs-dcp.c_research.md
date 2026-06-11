# Research: sources/bpf-next/drivers/crypto/mxs-dcp.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/mxs-dcp.c`
Purpose: Linux Crypto API driver for Freescale i.MX23/i.MX28 DCP hardware, exposing async AES-128 ECB/CBC, internal `paes` key-slot variants, and SHA1/SHA256. Important symbols: `struct dcp`, shared `struct dcp_coherent_block`, `mxs_dcp_start_dma()`, AES/SHA worker threads, per-channel queues/completions, capability bits, and OF match table for `"fsl,imx23-dcp"`/`"fsl,imx28-dcp"`. Dependencies/integration: platform driver, IRQs, `stmp_reset_block()`, optional `dcp` clock, DMA mapping, Linux crypto skcipher/ahash APIs, and SoC key-slot constants from `<soc/fsl/dcp.h>`; probe registers only capabilities present in `MXS_DCP_CAPABILITY1`. Risks/study notes: singleton `global_sdcp` makes the implementation intentionally single-instance; AES path bounce-copies through page-sized coherent buffers and rejects non-block-multiple lengths; SHA output is byte-reversed in software and has hardcoded null-hash behavior to match hardware; timeout/error paths are important because DMA descriptor mapping/unmapping is manual.
