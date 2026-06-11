# Research: sources/bpf-next/drivers/spi/spi-sn-f-ospi.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-sn-f-ospi.c`
- Purpose: Socionext F_OSPI spi-mem controller driver implementing indirect read/write flows for single/dual/quad/octal flash operations.
- Important symbols: `struct f_ospi` stores MMIO base, clock, mutex; `f_ospi_prepare_config()` / `f_ospi_unprepare_config()` stop/restart internal clocks around reconfiguration; `f_ospi_config_indir_protocol()` maps `spi_mem_op` bus widths, dummy cycles, direction, and sizes into `OSPI_PROT_CTL_INDIR`; `f_ospi_exec_op()` dispatches to indirect read/write.
- Dependencies/config: integrates with `spi_controller_mem_ops`, `spi_mem_default_supports_op`, `devm_spi_alloc_host`, clock API, OF property `num-cs`, and `socionext,f-ospi`.
- Integration role: presents a flash-focused controller with per-operation frequency (`mem_caps.per_op_freq`), size adjustment to `OSPI_DAT_SIZE_MAX`, and serialized access via `mutex`.
- Risks/study notes: only SDR is programmed despite octal-capable mode fields; unsupported directions/bus widths log warnings but some paths continue; `f_ospi_disable_irq_status(ospi, ~irq_stat_en)` assumes broad writable mask semantics and deserves hardware-spec verification.
