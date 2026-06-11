# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-async.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-async.c`
- Purpose: Token-based wait/dispatch/completion layer for OPAL asynchronous commands.
- Important symbols/config: token state machine (`UNALLOCATED`, `ALLOCATED`, `DISPATCHED`, `ABANDONED`, `COMPLETED`), allocation APIs `opal_async_get_token_interruptible()`, release APIs, wait APIs, and notifier `opal_async_comp_event()`.
- Dependencies/integration: token count comes from `/ibm,opal` property `opal-msg-async-num`; completions arrive as `OPAL_MSG_ASYNC_COMP` via the OPAL message notifier chain; callers are expected to use this layer when OPAL returns `OPAL_ASYNC_COMPLETION`.
- Risks/study notes: the API contract is strict: once a token is used for an async OPAL call, the caller must wait at least once before reusing other token APIs. Abandoned-token handling exists specifically to avoid leaks when waiters are interrupted.
