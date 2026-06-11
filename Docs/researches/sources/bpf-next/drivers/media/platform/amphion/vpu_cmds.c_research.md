# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_cmds.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_cmds.c`
- Purpose: queues, serializes, sends, and synchronizes firmware commands per instance, including timeout handling and pending-command tracking.
- Important symbols/config: `vpu_cmd_requests[]` maps blocking commands to expected responses; `vpu_request_cmd()` enqueues, `vpu_process_cmd_request()` pushes, `vpu_response_cmd()` clears pending work, and `sync_session_response()` implements wait/timeout/hang marking.
- Dependencies/integration: depends on RPC pack/send hooks, mailbox command trigger (`COMMAND`), per-core `cmd_lock`, instance `cmd_q`/`pending`, and message path calling `vpu_response_cmd()` on both unhandled and handled phases.
- Risks/study notes: response matching requires both response ID and handled phase; timeout recovery force-clears pending state and sets `hang_mask`; `CONFIGURE_CODEC`/`START` have a firmware wakeup workaround via `NOOP`, so boot/bringup bugs often show here first.
