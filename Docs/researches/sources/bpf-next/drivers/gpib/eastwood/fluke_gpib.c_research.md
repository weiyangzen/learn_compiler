# Research: sources/bpf-next/drivers/gpib/eastwood/fluke_gpib.c

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/eastwood/fluke_gpib.c`
- Purpose: GPIB driver for Fluke CDA hardware built around a CB7210-like core plus PL330 DMA, with three runtime personalities: `fluke_unaccel`, `fluke_hybrid`, and `fluke`.
- Important symbols: most standard operations are thin `nec7210_*` wrappers; accelerated paths are `fluke_accel_write()` and `fluke_accel_read()` using DMA and board-specific wait conditions; `fluke_gpib_internal_interrupt()` merges custom page-0 interrupt status with generic `nec7210` interrupt handling.
- Hardware specifics: paged MMIO access via `fluke_paged_read_byte()`/`write_byte()`; custom bus-status decoding from `BUS_STATUS`; `fluke_t1_delay()` toggles `AUX_HI_SPEED`/`AUX_LO_SPEED`; `return_to_local()` depends on undocumented `AUX_RTL2`.
- Integration role: attaches through a `platform_driver` matched by OF compatible `flk,fgpib-4.0`; resources 0/1/2 are GPIB MMIO, DMA port, and write-transfer counter; it also requests a pseudo IRQ to poll ATN/IFC-related state not covered by physical IRQs.
- DMA/read-write model: transfer setup disables relevant NEC7210 interrupts, enables DMA bits in `IMR2`, waits on `board->wait`, then re-enables interrupt bits in DMA callback. Hybrid mode disables DMA reads due to documented corruption risk.
- Risks: several visible attach failure paths do not unwind prior `request_mem_region()`/`ioremap()`/IRQ state locally; `fluke_allocate_private()` leaks `board->private_data` if DMA buffer allocation fails; DMA paths assume controller/channel behavior like `dmaengine_pause()` support and may return generic `-EFAULT` on residue sanity checks.
- Study notes: this file is rich in board-specific handshake reasoning. The comments around SGNS/SIDS, holdoff, and end-byte timing explain the hardware contract better than the generic core does.
