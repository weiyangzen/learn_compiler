# Research: sources/bpf-next/drivers/spi/spi-offload-trigger-adi-util-sigma-delta.c

Source group: `group-003307-7df4d193bf6a`
Grouped report: `Docs/researches/groups/group-003307-7df4d193bf6a_research.md`

## `sources/bpf-next/drivers/spi/spi-offload-trigger-adi-util-sigma-delta.c`
- Purpose: minimal SPI offload trigger provider for an ADI sigma-delta utility block; it only advertises a data-ready trigger source.
- Important symbols/config: `adi_util_sigma_delta_match()` matches `SPI_OFFLOAD_TRIGGER_DATA_READY` with zero arguments; `adi_util_sigma_delta_ops` only provides `.match`.
- Dependencies/integration: depends on the SPI offload trigger provider API in `linux/spi/offload/provider.h`; probe requires an enabled clock and registers the trigger with `devm_spi_offload_trigger_register()`.
- Risks: there is no validate/enable/disable/request/release path here, so all semantics beyond simple matching are delegated to consumers or the underlying hardware block. Probe hard-fails if the clock is unavailable.
- Study notes: this is mainly an adapter from firmware node presence to offload-trigger discovery.
