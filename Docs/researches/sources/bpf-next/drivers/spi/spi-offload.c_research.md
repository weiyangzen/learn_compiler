# Research: sources/bpf-next/drivers/spi/spi-offload.c

Source group: `group-003307-7df4d193bf6a`
Grouped report: `Docs/researches/groups/group-003307-7df4d193bf6a_research.md`

## `sources/bpf-next/drivers/spi/spi-offload.c`
- Purpose: shared SPI offload core that manages offload-provider objects, consumer acquisition, trigger discovery/registration, lifecycle, and optional DMA stream channel access.
- Important symbols/config: `devm_spi_offload_alloc()`, `devm_spi_offload_get()`, `devm_spi_offload_trigger_get()`, `spi_offload_trigger_validate()`, `spi_offload_trigger_enable()/disable()`, `devm_spi_offload_trigger_register()`, and internal `struct spi_offload_trigger` with `kref`, `fwnode`, `ops`, `priv`, and mutex.
- Dependencies/integration: ties SPI controllers exposing `get_offload/put_offload` to peripheral consumers; trigger lookup is firmware-based via `trigger-sources` and `#trigger-source-cells`. Uses devm actions heavily for cleanup and ref release.
- Risks: unmatched triggers return `-EPROBE_DEFER`, which is useful for provider/consumer ordering but can also mask a permanent mismatch. Unregistering a trigger nulls `ops`/`priv` under lock so stale references fail with `-ENODEV` rather than UAF; that is safe but can be surprising during teardown races.
- Study notes: the main flow is provider alloc/register -> consumer get -> trigger get by fwnode reference -> validate/enable/disable. The ordering in `spi_offload_trigger_enable()` is notable: offload-side `trigger_enable` runs before trigger-side `.enable`, with rollback on failure.
