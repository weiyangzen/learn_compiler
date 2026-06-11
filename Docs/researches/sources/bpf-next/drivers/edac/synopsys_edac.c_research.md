# Research: sources/bpf-next/drivers/edac/synopsys_edac.c

Source group: `group-001283-0c6df3c9a6c0`
Grouped report: `Docs/researches/groups/group-001283-0c6df3c9a6c0_research.md`

## `sources/bpf-next/drivers/edac/synopsys_edac.c`
- Purpose: Synopsys/Xilinx DDR ECC platform driver covering Zynq, ZynqMP, and generic Synopsys DDRC variants, with both polling and interrupt-driven EDAC modes plus optional debug poison injection.
- Important symbols/config: per-platform behavior is selected by `struct synps_platform_data` and `synps_edac_match[]`; error collection paths are `zynq_get_error_info()` and `zynqmp_get_error_info()`; probe path is `mc_probe()` -> `mc_init()` -> `setup_irq()`/polling. `quirks` flags (`DDR_ECC_INTR_SUPPORT`, `DDR_ECC_DATA_POISON_SUPPORT`, `DDR_ECC_INTR_SELF_CLEAR`) materially change register handling.
- Dependencies/integration: integrates with OF/platform bus, MMIO controller registers, EDAC core, IRQs, and optional `CONFIG_EDAC_DEBUG` sysfs/debug support for poison-address mapping derived from ADDRMAP registers.
- Risks: register layouts and semantics differ significantly between Zynq and ZynqMP/Synopsys; several flows depend on quirk flags being correct. `get_ecc_state()` both validates ECC mode and clears stale counters/status, so misreads alter device state during probe.
- Study notes: the address-map helpers under `CONFIG_EDAC_DEBUG` are the most architecture-specific logic; `handle_error()` shows what details are surfaced to EDAC for CE vs UE.
