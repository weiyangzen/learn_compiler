# Research: sources/bpf-next/drivers/s390/cio/chsc.c

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/chsc.c`
Purpose: low-level CHSC command layer plus event processing for channel-subsystem notifications, channel-path updates, measurement support, and miscellaneous facility queries.

- Important symbols: `chsc_error_from_response()` normalizes firmware response codes; `chsc_get_ssd_info()`, `chsc_ssqd()`, `chsc_sadc()`, `chsc_siosl()`, `chsc_pnso()`, `chsc_scud()` are direct request wrappers; `chsc_process_event_information()` loops over Store Event Information records.
- Event handling: NT0 handlers cover link incidents, resource accessibility, AP config change, CHP availability/configuration, SCM notifications, FCES; NT2 handles PCI events via `zpci_event_*`.
- Measurement/facility: `chsc_secm()` enables CSS channel measurement with CUB/ECUB pages; `chsc_get_channel_measurement_chars()` populates per-CHP `cmcb`, `cmg`, `shared`, `extended`, `speed`.
- Dependencies: shared scratch pages `sei_page` and `chsc_page` protected by `chsc_page_lock`; CSS global characteristics `css_general_characteristics` / `css_chsc_characteristics`; CHP/CSS/subchannel walkers.
- Integration role: foundational hardware interface used by CSS discovery, CHP sysfs/state management, CMF enablement, and `/dev/chsc` ioctl helpers.
- Risks: many commands serialize through one global page; callers must respect alignment/size expectations; SEI fallback for unsupported `ntsm` is stateful via static `ntsm_unsupported`.
- Study notes: the `chsc_det_chp_desc` macro generates format-specific descriptor fetchers; resource-accessibility and vary paths converge on subchannel rescans and driver `chp_event` callbacks.
