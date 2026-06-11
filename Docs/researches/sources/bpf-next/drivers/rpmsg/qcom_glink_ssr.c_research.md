# Research: sources/bpf-next/drivers/rpmsg/qcom_glink_ssr.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/qcom_glink_ssr.c`
- Purpose: RPMsg client implementing the GLINK SSR cleanup handshake used around subsystem restart.
- Important symbols: `do_cleanup_msg` and `cleanup_done_msg` are the protocol payloads; `glink_ssr` holds `rpmsg_endpoint`, notifier block, sequence number, and completion. `ssr_notifiers` is a global blocking notifier chain.
- Core logic: `qcom_glink_ssr_notify()` broadcasts a stopped-subsystem name. Each registered instance sends `GLINK_SSR_DO_CLEANUP`, increments `seq_num`, then waits up to `HZ` for a matching `GLINK_SSR_CLEANUP_DONE` in `qcom_glink_ssr_callback()`.
- Dependencies/integration: hooks into RPMsg (`rpmsg_driver` named `"glink_ssr"`) and exports a notifier entry point for remoteproc-side code (`<linux/remoteproc/qcom_rproc.h>`).
- Risks: `name_len` uses `strlen(ssr_name)` even though `name` is only 32 bytes and may be truncated by `strscpy()`, so payload metadata can diverge from payload contents. Blocking notifier callbacks wait synchronously for up to 1 second, which can stall restart sequencing.
- Study notes: this file is protocol glue, not transport logic. Sequence validation is the main correctness guard.
