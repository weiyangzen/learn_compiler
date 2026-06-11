# Research: sources/bpf-next/drivers/scsi/scsi_dh.c

Source group: `group-003273-1344a58edbe2`
Grouped report: `Docs/researches/groups/group-003273-1344a58edbe2_research.md`

## `sources/bpf-next/drivers/scsi/scsi_dh.c`
- Purpose: SCSI device-handler infrastructure for multipath / array-specific behavior, including registration, auto-selection, attachment, activation, and parameter setting.
- Important symbols: global handler registry `scsi_dh_list` under `list_lock`; static vendor/model-to-handler map `scsi_dh_blist[]`; `scsi_dh_lookup()`, `scsi_dh_handler_attach()`, `scsi_dh_activate()`, `scsi_dh_attach()`, and exported register/unregister helpers.
- Dependencies: `struct scsi_device_handler` callback table from `<scsi/scsi_dh.h>`, request-queue-to-device conversion via `scsi_device_from_queue()`, and module autoload through `request_module("scsi_dh_%s", name)`.
- Integration role: populates `sdev->handler`, which other core paths consult for `prep_fn`, `check_sense`, `activate`, `set_params`, and attach/detach semantics.
- Risks: name matching uses prefix `strncmp()` against handler names; auto-attach in `scsi_dh_add_device()` ignores attach errors by design; handler lookup is spinlock-protected but not reference-counted beyond module refs during attach.
- Study notes: ALUA is preferred automatically when `scsi_device_tpgs(sdev)` is true; otherwise the static vendor/model table drives default handler selection.
