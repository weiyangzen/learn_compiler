# Research: sources/bpf-next/sound/soc/intel/avs/apl.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/avs/apl.c`
- Purpose: Apollo Lake-specific AVS DSP operations implementation: interrupt handling, firmware log control/drain, coredump gathering, and D0ix policy.
- Important symbols: `avs_apl_dsp_interrupt()`, `avs_apl_enable_logs()`, `avs_apl_log_buffer_status()`, `avs_apl_coredump()`, `avs_apl_d0ix_toggle()`, `avs_apl_set_d0ix()`, and exported ops table `avs_apl_dsp_ops`.
- Dependencies: Uses common AVS infrastructure from `avs.h`, IPC helpers like `avs_ipc_set_enable_logs()`/`avs_ipc_set_d0ix()`, log-buffer helpers, topology/path structures, and HDA register access.
- Integration role: Supplies the `struct avs_dsp_ops` implementation for the APL platform, plugging into the generic AVS core via function pointers.
- Risks: D0ix decision scans all active paths/modules under `path_list_lock`; any copier gateway without LP buffers blocks low-power transition. Coredump logic depends on log buffer content ordering and uses polling waits with short timeout.
- Study notes: This file is a good modern counterpart to legacy SST platform-specific ops: much less custom mailbox handling, more structured platform callbacks.
