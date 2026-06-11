# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/rx.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/rx.c`
- Implements CSI receiver interrupt enable/translate/clear helpers, stream-format→MIPI-format mapping, compressed-format conversion, alignment calculation, and low-level RX port configuration/disable.
- Important areas: `ia_css_isys_rx_enable_all_interrupts`, `ia_css_isys_rx_translate_irq_infos`, `ia_css_isys_convert_stream_format_to_mipi_format`, `ia_css_isys_convert_compressed_format`, and `ia_css_isys_rx_configure`. The file contains the 2400 vs 2401 format tables and programs receiver registers directly.
- Risks/study notes: RX configuration comments admit global/shared 2ppc behavior and multi-stream concerns. `ia_css_isys_rx_clear_irq_info` writes recomposed bits back into the IRQ enable register rather than a visible status/ack register, which is surprising and worth verifying against hardware semantics.
