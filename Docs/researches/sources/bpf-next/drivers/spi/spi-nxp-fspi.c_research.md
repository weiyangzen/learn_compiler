# Research: sources/bpf-next/drivers/spi/spi-nxp-fspi.c

Source group: `group-003306-d7e451aa03ed`
Grouped report: `Docs/researches/groups/group-003306-d7e451aa03ed_research.md`

## `sources/bpf-next/drivers/spi/spi-nxp-fspi.c`

- Purpose: NXP FlexSPI controller driver for SPI-MEM devices, using dynamic LUT programming plus either IP FIFO access or AHB-mapped reads, with runtime PM and high-speed/DTR handling.
- Important symbols/configuration: `struct nxp_fspi_devtype_data` captures FIFO sizes, AHB buffer size, quirks, LUT count, and endianness; `nxp_fspi_prepare_lut()` builds the active command sequence into the last LUT slot; `FSPI_QUIRK_USE_IP_ONLY` and `FSPI_QUIRK_DISABLE_DTR` fence SoC-specific limitations.
- Dependencies: SPI-MEM, runtime PM, clocks, pinctrl, syscon/soc helpers for errata handling, completion IRQ, optional ACPI matching.
- Integration role: probe maps controller and memory windows, sets up clocks/PM, initializes the hardware in `nxp_fspi_default_setup()`, and registers a mem-only SPI controller; `exec_op()` selects the target chip/rate/mode, installs a LUT, then chooses AHB reads for larger reads or IP FIFO paths otherwise.
- Risks: DTR support is tightly constrained and effectively treated as 8D-8D-8D; data-size rules differ between TX FIFO, RX FIFO, and AHB paths; AHB reads are disabled on some SoCs/errata; controller state is reprogrammed when chip select, DTR mode, or max frequency changes, so race prevention relies on the mutex and runtime PM sequencing.
- Study notes: the core mental model is “one dynamic LUT entry plus two data paths.” Read `supports_op()`, `adjust_op_size()`, `prepare_lut()`, `select_mem()`, and `exec_op()` together; they define nearly all externally visible behavior.
