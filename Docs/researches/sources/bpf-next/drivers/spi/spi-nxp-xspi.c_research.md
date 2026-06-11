# Research: sources/bpf-next/drivers/spi/spi-nxp-xspi.c

Source group: `group-003307-7df4d193bf6a`
Grouped report: `Docs/researches/groups/group-003307-7df4d193bf6a_research.md`

## `sources/bpf-next/drivers/spi/spi-nxp-xspi.c`
- Purpose: SPI-mem host driver for NXP xSPI, with dynamic LUT programming, IP-bus command execution, and optional AHB-mapped reads. It is structured around `spi_controller_mem_ops` rather than generic `transfer_one`.
- Important symbols/config: `struct nxp_xspi`, `struct nxp_xspi_devtype_data`, `XSPI_SEQID_LUT` (single reused LUT slot 15), `XSPI_QUIRK_USE_IP_ONLY`, `nxp_xspi_mem_ops`, `nxp_xspi_mem_caps` (`dtr`, `per_op_freq`, `swap16`), and the large register/LUT opcode map.
- Dependencies/integration: plugs into `spi-mem`; uses runtime PM, clocks, IRQ completion, device-tree match data (`nxp,imx94-xspi`), and per-op frequency changes. `nxp_xspi_exec_op()` chooses AHB reads when possible, otherwise falls back to IP-triggered transfers.
- Risks: `nxp_xspi_select_mem()` is `void` and silently returns on clock reconfiguration failures, so later transfer code can proceed with partially updated controller state. FIFO helpers cast to `u32 *` on arbitrary buffers, which can be alignment-sensitive. Dummy-cycle comment says max 32 cycles but the code enforces `> 64`. DTR support is effectively only full `8D-8D-8D`.
- Study notes: follow `supports_op()` -> `select_mem()` -> `prepare_lut()` -> `ahb_read()`/`do_op()` -> `sw_reset()`. The reset/DLL/DDR paths are the hardware bring-up core; the LUT builder is the key spi-mem translation layer.
