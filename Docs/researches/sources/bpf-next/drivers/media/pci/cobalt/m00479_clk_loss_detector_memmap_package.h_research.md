# Research: sources/bpf-next/drivers/media/pci/cobalt/m00479_clk_loss_detector_memmap_package.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/m00479_clk_loss_detector_memmap_package.h`
- Purpose: generated ABI for test-clock loss detection.
- Important symbols: `ctrl`, `status`, `ref_clk_cnt_val`, `test_clk_cnt_val`; `CLOCK_MISSING` bit.
- Dependencies: programmed in `cobalt_start_streaming()` and checked in IRQ handler.
- Integration role: early detection of missing pixel clock before enabling stable capture.
- Study notes: threshold uses 0.5% margin below nominal pixel clock per comment in V4L2 code.
