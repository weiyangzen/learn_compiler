# Research: sources/bpf-next/drivers/spi/spi-mtk-nor.c

Source group: `group-003306-d7e451aa03ed`
Grouped report: `Docs/researches/groups/group-003306-d7e451aa03ed_research.md`

## `sources/bpf-next/drivers/spi/spi-mtk-nor.c`

- Purpose: Dedicated MediaTek SPI-NOR controller driver exposing optimized SPI-MEM operations for common NOR read/program patterns plus a tiny generic-program path.
- Important symbols/configuration: `struct mtk_nor_caps` defines DMA address width and `extra_dummy_bit`; `mtk_nor_match_read()`/`mtk_nor_match_prg()` decide whether an op can use fast controller paths; `MTK_NOR_PP_SIZE`, `MTK_NOR_DMA_ALIGN`, and `MTK_NOR_BOUNCE_BUF_SIZE` shape transfer limits.
- Dependencies: SPI-MEM, runtime PM, multiple controller clocks (`spi`, `sf`, optional `axi`, `axi_s`), DMA mapping/coherent bounce buffer, optional IRQ completion for DMA reads.
- Integration role: probe registers a `spi_controller` with `mem_ops` and a generic `transfer_one_message()` fallback for very small custom program-style transactions; read/program ops are translated into DMA, buffered page program, unbuffered single-byte program, or PRG register sequences.
- Risks: hardware acceleration only covers narrow opcode/buswidth/dummy combinations; read DMA requires strict address/alignment handling and can bounce; write-buffer enable/disable state persists across ops; driver includes a one-shot retry after DMA read “bus glitch,” which hints at hardware fragility.
- Study notes: read the dispatch chain `supports_op()` -> `adjust_op_size()` -> `exec_op()` first; the file is mostly about deciding which controller engine applies to a given SPI-MEM op.
