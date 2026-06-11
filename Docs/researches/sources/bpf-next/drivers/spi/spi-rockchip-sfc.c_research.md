# Research: sources/bpf-next/drivers/spi/spi-rockchip-sfc.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-rockchip-sfc.c`

- Purpose: SPI-mem-only driver for Rockchip Serial Flash Controller (SFC), aimed at NOR-style flash transactions through `spi_controller_mem_ops`.
- Important symbols/configuration: register map around `SFC_CTRL`, `SFC_CMD`, `SFC_DATA`, interrupt bits `SFC_IMR_*`/`SFC_RISR_*`, DMA threshold `SFC_DMA_TRANS_THRETHOLD`, max speed `SFC_MAX_SPEED`, autosuspend delay `ROCKCHIP_AUTOSUSPEND_DELAY`, per-controller state in `struct rockchip_sfc`.
- Core flow: `rockchip_sfc_exec_mem_op()` does runtime-PM acquire, optional per-op clock retune, `rockchip_sfc_adjust_op_work()` dummy-to-address workaround, `rockchip_sfc_xfer_setup()`, then either FIFO polling (`rockchip_sfc_xfer_data_poll()`) or DMA (`rockchip_sfc_xfer_data_dma()`), followed by `rockchip_sfc_xfer_done()`.
- Dependencies/integration: Linux SPI memory framework (`spi-mem.h`), runtime PM, common clock framework, DMA mapping APIs, platform IRQ, OF/ACPI clock-property split, pinctrl sleep/default state hooks.
- Notable hardware handling: version-aware clock doubling for `SFC_VER_8+`; v4+ uses `SFC_LEN_CTRL`/`SFC_LEN_EXT`; DMA buffer is a preallocated, permanently mapped bounce buffer sized by `max_iosize`.
- Risks: `rockchip_sfc_get_max_iosize()` always returns `SFC_MAX_IOSIZE_VER3` despite v4 constants existing; `rockchip_sfc_adjust_op_work()` casts away `const` and mutates the passed op; `rockchip_sfc_exec_mem_op()` ignores failures from `rockchip_sfc_xfer_setup()` because it always returns 0 today; `remove()` always unmaps/frees DMA resources without checking `use_dma`.
- Study notes: this driver is a good example of SPI-mem controller adaptation rather than generic `transfer_one`; pay attention to chipselect-specific register windows via `SFC_CS1_REG_OFFSET` and the dummy-cycle encoding rules.
