# Research: sources/bpf-next/drivers/scsi/aacraid/dpcsup.c

Source group: `group-003171-4af219f359d2`
Grouped report: `Docs/researches/groups/group-003171-4af219f359d2_research.md`

## `sources/bpf-next/drivers/scsi/aacraid/dpcsup.c`
- Purpose: deferred/interrupt-side completion handling for normal command and response queues, plus SRC-style AIF retrieval and dispatch.
- Important symbols: `aac_response_normal()`, `aac_command_normal()`, `aac_aif_callback()`, and `aac_intr_normal()`; together they convert queue entries or RRQ handles back into `fib` objects and finish them.
- Dependencies: queue access helpers from `commsup.c`, global FIB counters in `aac_config`, callback conventions on `fib->callback`, and hardware IRQ frontends that call into these routines.
- Integration role: this file is the common completion engine used by legacy queue-driven interrupt paths and newer direct-handle interrupt paths; it is where async callbacks, sync waiters, AIF queuing, and timeout-marked FIB cleanup converge.
- Risks: callback paths may free the FIB immediately, so post-callback access is unsafe and called out in comments; timed-out FIBs are specially drained; `management_fib_count` decrements happen here for waited/native completions; `aac_command_normal()` may fall back to a stack `fibctx` when allocation fails, which changes behavior to immediate adapter completion instead of queued thread handling.
- Study notes: compare `aac_response_normal()` with `aac_intr_normal()` to see the same completion semantics expressed through two transport styles: ring-queue response entries versus direct firmware handles/fast-response bits.
