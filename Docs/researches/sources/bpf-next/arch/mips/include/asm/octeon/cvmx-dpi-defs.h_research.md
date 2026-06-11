# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-dpi-defs.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-dpi-defs.h`
- Purpose: MMIO/bitfield description for the DPI block, covering DMA engines, request/response error handling, SLI port config, interrupts, and chip-family register layout differences.
- Important symbols: address macros like `CVMX_DPI_CTL`, `CVMX_DPI_DMA_CONTROL`, `CVMX_DPI_DMAX_*`, `CVMX_DPI_SLI_PRTX_CFG`; `CVMX_DPI_SLI_PRTX_ERR()` is a family-sensitive inline address selector; unions model control/status CSRs such as `cvmx_dpi_dma_control`, `cvmx_dpi_int_en`, `cvmx_dpi_req_err_rsp`, `cvmx_dpi_sli_prtx_cfg`.
- Dependencies/integration: relies on `CVMX_ADD_IO_SEG`, `cvmx_get_octeon_family()`, `OCTEON_*` model macros, and `OCTEON_IS_MODEL()`; intended to back higher-level DMA/DPI driver code.
- Integration role: this is ABI-critical register metadata for programming the DPI engine and decoding interrupt/error state in a model-aware way.
- Risks/study notes: many unions have per-family variants with materially different widths (`addr`, `qen`, `ffp`, etc.); using generic layouts on the wrong chip would corrupt programming; some macros mask offsets, so callers should know hardware queue/port count limits rather than rely on accidental wraparound.
