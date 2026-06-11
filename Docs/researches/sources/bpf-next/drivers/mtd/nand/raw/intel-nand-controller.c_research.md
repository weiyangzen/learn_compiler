# Research: sources/bpf-next/drivers/mtd/nand/raw/intel-nand-controller.c

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/intel-nand-controller.c`
- Purpose: Intel LGM external bus NAND controller driver with DMA-backed page I/O and host ECC.
- Important symbols: `struct ebu_nand_controller` combines EBU bus registers, HSNAND engine registers, DMA channels, and one `nand_chip`; `ebu_nand_set_timings()` translates NAND SDR timings into `EBU_BUSCON`; `ebu_nand_trigger()` programs HSNAND page command state; `ebu_dma_start()` runs one DMA transfer with a completion callback.
- ECC/configuration: `ebu_nand_attach_chip()` derives supported ECC strength/size combinations, computes ECC byte count, validates OOB space, fills `nd_para0`, installs a custom OOB layout, and assigns hardware `read_page`/`write_page`.
- Dependencies: requires named MMIO resources `ebunand`, `hsnand`, `nand_csN`, and `addr_selN`, an enabled clock, DMA channels `tx` and `rx`, and a single child NAND node with `reg`.
- Integration role: uses `exec_op` for command/address/data/status traffic, but bypasses that path for full-page ECC transfers using the controller’s dedicated HSNAND engine plus DMA.
- Risks: DMA unmap path is inconsistent: mapping is done against `chan->device->dev` but error cleanup uses `ebu_host->dev`. `chip_np` is released only on error, so success path keeps a reference. `ebu_nand_waitrdy()` passes millisecond values directly to `readl_poll_timeout`, whose timeout parameter is in microseconds, so call sites multiplying by `1000` become important to read carefully.
- Study notes: useful example of a driver that mixes generic `exec_op` support with controller-specific accelerated page operations.
