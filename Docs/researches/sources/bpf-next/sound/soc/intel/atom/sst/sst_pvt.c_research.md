# Research: sources/bpf-next/sound/soc/intel/atom/sst/sst_pvt.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_pvt.c`
- Purpose: Miscellaneous low-level helpers for register I/O, state changes, blocking waits, IPC message construction, private-ID allocation, and dispatch-list posting.
- Important symbols: `sst_shim_read/write[64]()`, `sst_wait_timeout()`, `sst_create_ipc_msg()`, `sst_prepare_and_post_msg()`, `sst_assign_pvt_id()`, `get_stream_info()`, `get_stream_id_mrfld()`, `relocate_imr_addr_mrfld()`.
- Dependencies: Used pervasively by the rest of the SST core. It depends on the central `intel_sst_drv` data model and wait queue.
- Integration role: Provides the common mechanics that higher-level code builds on: all structured IPC send paths eventually funnel through `sst_prepare_and_post_msg()`.
- Risks: `sst_wait_timeout()` returns `-block->ret_code`, so callers must know firmware return-code polarity; on timeout it writes `sst_state = SST_RESET` without taking `sst_lock` through `sst_set_fw_state_locked()`. Private-ID space is only 15 blocks wide.
- Study notes: This file is small but foundational. `sst_prepare_and_post_msg()` is the most important function to trace because it bundles header creation, dispatch, optional response wait, and response payload duplication.
