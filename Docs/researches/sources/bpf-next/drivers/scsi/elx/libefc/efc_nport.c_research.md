# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_nport.c

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_nport.c`
Purpose: nport object lifecycle and nport state machines for physical ports and NPIV vports.

Important symbols/configuration: `efc_nport_alloc/free/find/attach`, vport helpers (`efc_vport_start`, `efc_nport_vport_new/del`, `efc_vport_create_spec`), and SM states `__efc_nport_allocated`, `__efc_nport_vport_init`, `__efc_nport_vport_wait_alloc`, `__efc_nport_vport_allocated`, `__efc_nport_attached`, `__efc_nport_wait_shutdown`, `__efc_nport_wait_port_free`.

Dependencies/integration: depends on domain ownership, node lookup xarrays, command layer, and fabric/device states for logout/shutdown. It also updates backend callbacks `tt.new_nport` / `tt.del_nport`.

Risks/study notes: `efc_nport_alloc()` forces `enable_ini = 0` when `domain->efc->enable_ini` is true; that is a visible behavioral surprise and may be intentional inversion or a bug. Shutdown behavior differs for vports because the FLOGI node may send LOGO to the fabric first. Reference management spans domain refs, node refs, vport-held refs, and transient frame processing.
