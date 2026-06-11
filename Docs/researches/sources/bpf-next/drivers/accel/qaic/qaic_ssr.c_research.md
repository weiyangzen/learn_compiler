# Research: sources/bpf-next/drivers/accel/qaic/qaic_ssr.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/qaic/qaic_ssr.c`
- Purpose: handles subsystem-reset coordination over MHI `QAIC_SSR`, including SSR state events per DBC and multi-step crashdump download/coredump production.
- Important symbols/configuration: SSR command/event bits (`DEBUG_TRANSFER_INFO`, `MEMORY_READ`, `SSR_EVENT`, `BEFORE_*`, `AFTER_*`), crashdump structs (`ssr_dump_info`, `ssr_crashdump`, `debug_info_table`), dump file metadata (`QAIC_SSR_DUMP_V1_MAGIC`), and work handlers `ssr_worker` / `ssr_dump_worker`.
- Dependencies: MHI SSR channel, DBC state machine (`set_dbc_state`, `qaic_dbc_enter_ssr`, `qaic_dbc_exit_ssr`), devcoredump, managed allocation from DRM, and device reset via `mhi_soc_reset()`.
- Integration role: bridges firmware SSR protocol into host-visible DBC state transitions and optional crashdump capture before allowing a DBC back to `IDLE`.
- Risks: crashdump collection is stateful and interruptible; mismatched DBC/event ordering forces NACK/reset paths; ownership of the reusable MEMORY_READ request buffer is subtle (`read_buf_req_queued`); failures during dump download fall back to full device reset.
