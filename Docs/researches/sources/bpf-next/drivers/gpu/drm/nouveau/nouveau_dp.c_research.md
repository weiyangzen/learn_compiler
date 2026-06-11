# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dp.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dp.c`
Handles DisplayPort probing, capability discovery, link training, hotplug IRQ service, MST detection, and mode validation for Nouveau encoders. Major symbols are module param `nouveau_mst`, capability probing helpers (`nouveau_dp_probe_dpcd`, `nouveau_dp_probe_lttpr`), training helpers (`nouveau_dp_train_link`, `nouveau_dp_train`), and runtime checks (`nouveau_dp_link_check`, `nv50_dp_mode_valid`).

Dependencies include DRM DP helper APIs, MST manager support, AUX transactions, and Nouveau encoder/connector/NVIF outp abstractions. The code reads DPCD, LTTPR, supported link rates, downstream port info, sink count, and then publishes negotiated rate/lane constraints back to firmware via `nvif_outp_dp_rates()`.

Integration role: this is the DP policy layer between hardware-specific `nvif_outp_*` operations and DRM connector state. It decides SST vs MST, powers AUX on/off, retrains links after degradation, and validates modes against sink/branch bandwidth. Hotplug work also routes MST service or sink-count changes into `nouveau_connector_hpd()`.

Risks/study notes: a lot of state is protected by `outp->dp.hpd_irq_lock`, so concurrency with reprobe/resume matters. eDP is treated specially for non-hotpluggable behavior and rate-table parsing. Training fallback logic is iterative and hardware-sensitive; failures often only return `false`, so when debugging link issues, inspect the exact point of DPCD or `nvif_outp_dp_*` failure.
