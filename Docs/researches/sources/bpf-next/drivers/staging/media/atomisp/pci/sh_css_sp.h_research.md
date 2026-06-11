# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_sp.h

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_sp.h`
Purpose: public interface for the SP-control implementation in `sh_css_sp.c`. It declares pipeline init/uninit, SP boot/start, host-to-SP frame/metadata updates, DMA debug controls, input formatter/sync generator programming, and exposes the global staging structs.

Important symbols: `sh_css_sp_init_pipeline`, `sh_css_sp_start_isp`, `sh_css_write_host2sp_command`, `sh_css_update_host2sp_offline_frame`, `sh_css_sp_set_if_configs`, `sh_css_sp_reset_global_vars`, and the `extern` globals. Integration role: this header is the contract used by other CSS modules to feed SP firmware.

Risks/study notes: exposing mutable globals (`sh_css_sp_group`, `sh_css_sp_stage`, `sh_css_isp_stage`) increases cross-module coupling and makes call ordering important.
