# Research: sources/bpf-next/drivers/s390/net/fsm.h

Source group: `group-003161-8ed149032bf6`
Grouped report: `Docs/researches/groups/group-003161-8ed149032bf6_research.md`

## `sources/bpf-next/drivers/s390/net/fsm.h`
- Purpose: public header for the generic FSM helper, defining structures, inline dispatch/state helpers, and timer APIs.
- Important symbols: `fsm_function_t`, `fsm`, `fsm_instance`, `fsm_node`, and `fsm_timer`; inline `fsm_event()` dispatches based on current state and event index into the jump matrix; `fsm_newstate()` atomically updates state and wakes waiters; `fsm_getstate()` is a simple atomic read.
- Configuration/debugging: `FSM_DEBUG`, `FSM_TIMER_DEBUG`, and `FSM_DEBUG_HISTORY` compile in printk tracing and bounded history recording; `FSM_HISTORY_SIZE` controls the ring buffer size when enabled.
- Dependencies: kernel atomics, timers, wait queues, strings, and slab APIs.
- Integration role: defines the minimal ABI consumed by `ctcm_fsms.c`, `ctcm_main.c`, and `ctcm_mpc.c`; all higher-level FSM behavior relies on these inline semantics.
- Risks: `fsm_event()` returns nonzero both for invalid input and for “no action defined”, so callers that do not distinguish those cases may lose diagnostics; state/event numbers are trusted once range checks pass.
- Study notes: the inline `fsm_event()` indexing formula `nr_states * event + state` explains why the enum ordering in the CTCM headers is critical.
