# Research: sources/bpf-next/drivers/scsi/bfa/bfad_attr.c

Source group: `group-003188-5bf10cce78ed`
Grouped report: `Docs/researches/groups/group-003188-5bf10cce78ed_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfad_attr.c`
Purpose: exposes the driver’s Fibre Channel transport attributes and sysfs host/vport attributes to the SCSI/FC midlayer. It is the control-plane glue between `struct Scsi_Host` / `struct fc_vport` objects and the lower `bfa_*` / `bfa_fcs_*` state.

Important symbols/configuration: `bfad_im_fc_function_template` and `bfad_im_vport_fc_function_template` define the FC transport callbacks. Host/target getters translate driver state into FC transport fields (`fc_host_*`, `fc_starget_*`). Sysfs attributes are grouped in `bfad_im_host_groups` and `bfad_im_vport_groups`; exposed strings include serial/model/firmware/driver versions and discovered-port count.

Dependencies: relies on `bfad_drv.h`/`bfad_im.h` types (`bfad_s`, `bfad_im_port_s`, `bfad_itnim_s`) plus FC transport macros from the SCSI FC stack. Nearly every dynamic read goes through `bfa_fcs_*`, `bfa_fcport_*`, or `bfa_port_*`, often under `bfad->bfad_lock`. Completion-based async HAL calls appear in stats collection/reset and host LIP issuance.

Integration role: this file is where userspace-facing FC transport state is materialized. Vport lifecycle hooks (`bfad_im_vport_create/delete/disable/set_symbolic_name`) connect FC transport NPIV operations to internal vport objects and SCSI host allocation/free paths. `bfad_im_set_rport_loss_tmo()` also bridges stack policy to firmware path timeout behavior.

Risks: several operations block waiting for completions after issuing HAL commands; caller context matters. `bfad_im_vport_create()` uses `strcpy()` into firmware config storage and has a likely free variable/reference bug around `supported_fc4s` rather than port-scoped capability. Shared `bfad->link_stats` is reused for `get_stats`, so concurrent callers can observe overwritten data. Attribute getters frequently assume `hostdata[0]` and object relationships are intact.

Study notes: track the repeated object walk `Scsi_Host -> hostdata[0] -> bfad_im_port_s -> bfad_s/bfad_port_s`. The FC transport templates are the key exported ABI surface. Compare base-port and vport templates: the vport variant omits BSG/LIP/vport-management callbacks.
