# Research: sources/bpf-next/arch/arm/mach-imx/ssi-fiq.S

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/ssi-fiq.S`
- Hand-written FIQ handler that services SSI TX/RX FIFO activity from fixed buffers. It uses `r8`/`r9` packed offset+size state, conditionally pumps four 16-bit words per invocation, and handles AC97 slot-skipping on RX.
- Important symbols are the raw label range `imx_ssi_fiq_start`..`imx_ssi_fiq_end` and mutable words `imx_ssi_fiq_base`, `imx_ssi_fiq_rx_buffer`, `imx_ssi_fiq_tx_buffer`. Risks/study notes: it is intentionally not marked with `ENDPROC()` because the code body is copied elsewhere; callers must honor the register contract.
