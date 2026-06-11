# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/Kconfig

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/Kconfig`
- Purpose: build-time configuration for the Intel IDPF driver.
- Important symbols/configuration: `CONFIG_IDPF` builds the driver as `idpf`; it depends on `PCI_MSI` and `PTP_1588_CLOCK_OPTIONAL`, and selects `DIMLIB` and `LIBETH_XDP`. `CONFIG_IDPF_SINGLEQ` enables legacy single-queue support.
- Dependencies: kernel Kconfig symbols for PCI MSI, PTP clock support, DIM, and XDP library infrastructure.
- Integration role: controls whether the entire IDPF driver is available and whether optional single-queue datapath code is compiled in.
- Risks: `IDPF_SINGLEQ` explicitly adds runtime checks and code size; the help text says it should only be enabled for hardware that requires it.
- Study notes: this file establishes that split-queue is the default model and single-queue is legacy/optional, which explains later `IS_ENABLED(CONFIG_IDPF_SINGLEQ)` checks.
