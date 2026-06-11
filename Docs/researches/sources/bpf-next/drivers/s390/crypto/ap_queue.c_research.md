# Research: sources/bpf-next/drivers/s390/crypto/ap_queue.c

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/crypto/ap_queue.c`
- Purpose: AP queue device implementation, including queue sysfs, send/receive mechanics, reset/bind/associate flows, and the AP queue state machine.
- Important symbols: state handlers `ap_sm_*`, jump table `ap_jumptable`, message APIs `ap_queue_message`, `ap_cancel_message`, `ap_flush_queue`, `ap_queue_usable`, device lifecycle helpers `ap_queue_create`, `ap_queue_init_state`, `ap_queue_prepare_remove`, `ap_queue_remove`.
- Dependencies: low-level AP instructions (`ap_nqap`, `ap_dqap`, `ap_rapq`, `ap_aqic`, `ap_bapq`, `ap_aapq`, `ap_zapq`), AP bus globals/locks, secure-execution bind-state constants, and tracepoints from `<asm/trace/ap.h>`.
- Integration role: this is the execution engine for AP requests after the bus enumerates queue devices. Higher-level crypto handlers rely on queue usability and completion semantics implemented here.
- Risks: message ownership/callback execution occurs under queue lock in some paths; lost replies are tolerated via psmid lookup failures; SE bind/associate flows add more states and failure modes; queue reset/flush may complete requests with `-EAGAIN`.
- Study notes: the queue state machine is the core runtime behavior of the AP subsystem. Track `requestq`, `pendingq`, `queue_count`, and `reply` together.
