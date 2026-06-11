# Research: sources/bpf-next/sound/hda/controllers/acpi.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/controllers/acpi.c`
Purpose: platform-driver wrapper for HDA controllers described via ACPI resources rather than PCI.

Important symbols/configuration:
- `struct hda_acpi` embeds `struct azx`, `struct snd_card`, mapped regs, and async `probe_work`.
- Optional match-time customization via `struct hda_data { short_name, long_name, flags }`.
- Power management uses `SYSTEM_SLEEP_PM_OPS`; runtime PM is not implemented here.

Dependencies:
- Platform device resource helpers: `platform_get_irq`, `devm_platform_get_and_ioremap_resource`, `devm_request_irq`.
- Shared HDA controller helpers: `azx_bus_init`, `azx_init_streams`, `azx_alloc_stream_pages`, `azx_init_chip`, `azx_probe_codecs`, `azx_codec_configure`.

Integration role:
- Creates an ALSA card, initializes the generic `azx` controller state, then probes/configures codecs in deferred work.
- ACPI match table currently special-cases NVIDIA IDs with `AZX_DCAPS_CORBRP_SELF_CLEAR`.

Risks:
- `hda_acpi_probe_work()` returns on failures without freeing the card; cleanup relies on later device removal/free path.
- Probe is async via workqueue, so consumers must tolerate partially created but not yet registered cards.
- `hda->data` may be an all-zero devm allocation if no ACPI `driver_data` is supplied; defaults are intentionally minimal.

Study notes:
- Good minimal example of reusing `struct azx` without PCI-specific setup.
