# Research: sources/bpf-next/drivers/w1/masters/omap_hdq.c

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/w1/masters/omap_hdq.c`
Purpose: OMAP HDQ/1-Wire controller driver supporting HDQ mode and 1-wire mode.

Important symbols/configuration: HDQ register/bit definitions, `struct hdq_data`, interrupt-driven transfer completion, runtime PM hooks, module param `w1_id` for HDQ-mode slave discovery, and mode selection via DT property `ti,mode`. W1 mode adds `triplet`; HDQ mode installs a custom single-slave search.

Dependencies: platform MMIO, IRQs, runtime PM, OF matching, wait queues, mutex/spinlock coordination, W1 core.

Integration role: adapts a controller that can operate either as HDQ or W1, exposing appropriate W1 master callbacks based on DT configuration.

Risks: `omap_w1_master` is a file-scope static object mutated at probe time, which is fragile if multiple devices with different modes coexist; IRQ-status handling is shared-state and timing-sensitive; runtime PM failures short-circuit reads/writes/reset.

Study notes: HDQ mode is not a full normal W1 bus search; it fabricates one ROM ID using `w1_id` and CRC, reflecting protocol limitations documented in comments.
