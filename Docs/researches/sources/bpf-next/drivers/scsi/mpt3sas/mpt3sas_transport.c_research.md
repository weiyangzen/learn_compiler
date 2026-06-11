# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_transport.c

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_transport.c`
- Purpose: bridges `mpt3sas` firmware/config pages and the Linux SAS transport class. It builds/removes SAS ports and phys, exposes link/error/slot/enclosure operations, and sends SMP passthrough requests for expanders.
- Important symbols: `_transport_set_identify()` populates `struct sas_identify` from SAS device page 0; `mpt3sas_transport_port_add()/..._remove()` own port lifecycle; `mpt3sas_transport_add_host_phy()/...add_expander_phy()` publish phys; `_transport_get_linkerrors()`, `_transport_phy_reset()`, `_transport_phy_enable()`, `_transport_phy_speed()` back the transport callbacks; `_transport_smp_handler()` handles BSG SMP jobs.
- Dependencies: Linux SAS transport APIs (`sas_phy_alloc`, `sas_port_add`, `sas_rphy_add`, `sas_end_device_alloc`, `sas_expander_alloc`), MPT config accessors and internal discovery objects from `mpt3sas_base.h`, DMA-coherent buffers for SMP payloads, and adapter-global `transport_cmds` serialization.
- Integration role: exports `mpt3sas_transport_functions` for transport attachment and `mpt3sas_transport_done()` as the internal completion path for transport-generated firmware commands.
- Risks: transport command paths are single-threaded through `ioc->transport_cmds`; timeouts can escalate to host reset. `_transport_expander_phy_control()` sets `RequestDataLength` using `sizeof(struct phy_error_log_request)` instead of `phy_control_request`, which looks like a request-size bug. The expander report-manufacture gate compares `sas_identify.device_type` against MPI device-info constants rather than SAS transport enums, which may suppress the call unless values happen to match.
- Study notes: most state is split across `_sas_node`, `_sas_port`, `_sas_phy`, `_sas_device`, and `hba_port`; the port add/remove code is the best entry point for understanding how firmware discovery becomes Linux transport objects.
