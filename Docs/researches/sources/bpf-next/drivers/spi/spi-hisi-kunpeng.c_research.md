# Research: sources/bpf-next/drivers/spi/spi-hisi-kunpeng.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-hisi-kunpeng.c`
- Purpose: HiSilicon Kunpeng SPI controller driver for generic SPI transfers using IRQ-driven FIFO I/O.
- Important symbols/config: `struct hisi_spi` tracks MMIO, FIFO depth, live tx/rx pointers, and debugfs state; `struct hisi_chip_data` caches per-device control bits and derived divisors. `hisi_calc_effective_speed()` computes `(1 + div_post) * div_pre`, `hisi_spi_transfer_one()` programs `CR`, primes transfer state, and enables IRQs, and `hisi_spi_irq()` drains RX / refills TX until completion.
- Dependencies/integration: uses firmware properties `spi-max-frequency` and optional `num-cs`, debugfs register dump support, and the SPI core’s `setup`, `cleanup`, `transfer_one`, and `handle_err` hooks.
- Risks: transfer sizing assumes `len` is divisible by the active frame width (`tx_len = len / n_bytes`); overflow handling is coarse (`-EIO` + finalize); timeout/error recovery just disables the controller then sleeps 10 ms to let a racing IRQ finish.
- Study notes: good compact example of per-device cached control words and divisor decomposition, plus debugfs register exposure for bring-up.
