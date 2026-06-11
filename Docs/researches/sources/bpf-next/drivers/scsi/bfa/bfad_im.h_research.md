# Research: sources/bpf-next/drivers/scsi/bfa/bfad_im.h

Source group: `group-003188-5bf10cce78ed`
Grouped report: `Docs/researches/groups/group-003188-5bf10cce78ed_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfad_im.h`
Purpose: declares initiator-mode interfaces, small helper types, and per-command/per-port/per-ITNIM structures shared across IM-related source files.

Important symbols/configuration: `struct bfad_cmd_priv` stores task-management wait/completion state in `scsi_cmd_priv`. `struct bfad_itnim_data_s` is the per-rport `dd_data` payload used to find the driver ITNIM. `struct bfad_im_port_s` owns the SCSI host, mapped-ITNIM list, bindings, and optional `fc_vport`. `struct bfad_itnim_s` holds FC transport/workqueue/rport linkage and queue-depth timestamps. Exported constants include target/LUN limits and TM timeouts.

Dependencies: includes `bfa_fcs.h` and relies on driver types from `bfad_drv.h` in function prototypes. Consumers include `bfad_im.c`, `bfad_attr.c`, and `bfad_bsg.c`.

Integration role: this is the IM-facing contract between the transport/data-path code and the rest of the driver. It also provides the `bfad_get_im_port()` inline accessor and vendor-event posting helper `bfad_im_post_vendor_event()`.

Risks: `bfad_itnim_s` state is manipulated from different contexts; only the enum and fields are declared here, so readers must infer locking from callers. `bfad_cmd_priv.status` packs two meanings into one word: IO completion bit and shifted `bfi_tskim_status`, which is compact but easy to misuse. `bfad_im_post_vendor_event()` queues work only if `BFAD_FC4_PROBE_DONE` is set, so event delivery depends on broader probe state.

Study notes: use this header as the map for object relationships. `fc_rport->dd_data -> bfad_itnim_data_s -> bfad_itnim_s` is a recurring lookup chain across attribute, BSG, and queuecommand paths.
