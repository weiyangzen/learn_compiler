# Research: sources/bpf-next/lib/irq_poll.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/irq_poll.c`
- Purpose: block-layer-style interrupt polling framework, conceptually similar to NAPI, driven from a softirq.
- Important symbols/config: `irq_poll_sched`, `irq_poll_complete`, `irq_poll_disable/enable/init`; per-CPU pending list `blk_cpu_iopoll`; global `irq_poll_budget`; `irq_poll_softirq()` enforces budget and a one-jiffy time window.
- Dependencies: softirq infrastructure, per-CPU lists, CPU hotplug (`cpuhp_setup_state_nocalls`), sleep/delay APIs.
- Integration role: lets drivers switch completion processing from hard IRQ context into softirq polling with budgeted fairness.
- Risks: driver `poll()` must obey ownership rules around `IRQ_POLL_F_SCHED`; disable path busy-waits with `msleep(1)` until scheduling clears; long-running pollers can rearm softirq repeatedly.
- Study notes: CPU-dead callback splices orphaned per-CPU poll lists onto the current CPU so work is not stranded.
