# Research: sources/bpf-next/drivers/edac/sifive_edac.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/sifive_edac.c`
- Purpose: thin SiFive EDAC adapter that converts SiFive CCACHE ECC notifications into EDAC device events.
- Important symbols:
  - `struct sifive_edac_priv` stores a notifier and the registered EDAC device.
  - `ecc_err_event()` maps `SIFIVE_CCACHE_ERR_TYPE_UE/CE` to `edac_device_handle_ue/ce`.
  - `ecc_register()` allocates the EDAC device, registers it with the core, then subscribes to `register_sifive_ccache_error_notifier()`.
  - Module init creates a synthetic platform device with `platform_device_register_simple()` and binds EDAC state to it.
- Dependencies: SiFive CCACHE notifier API, EDAC device core, platform-device helpers.
- Integration role: there is no hardware probe here; the module instantiates its own platform device solely to anchor the EDAC device and notifier lifecycle.
- Risks:
  - Assumes only one global device instance (`sifive_pdev`).
  - The driver does not inspect any hardware state directly; correctness depends entirely on the notifier source.
- Study notes: this is notifier glue, not a controller driver.
