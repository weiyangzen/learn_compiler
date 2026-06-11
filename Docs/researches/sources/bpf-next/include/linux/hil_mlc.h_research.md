# Research: sources/bpf-next/include/linux/hil_mlc.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hil_mlc.h`
- Purpose: internal API/state definitions for the HP-HIL Master Link Controller state machine.
- Important symbols: state-engine actions (`enum hilse_act`), callback type `hilse_func`, node descriptor `struct hilse_node`, backend method types (`hil_mlc_cts/out/in`), per-device info buffers, serio mapping, and the large `struct hil_mlc` with semaphores, packet queues, device maps, serio endpoints, and tasklet.
- Dependencies/integration: builds on `linux/hil.h`, time, interrupts, semaphores, serio, and lists; this is the controller-side orchestrator sitting between low-level SDC/MLC transport and serio/input exposure.
- Risks: state machine uses integer node indices and multiple branch targets (`good/bad/ugly`), so debugging flow is nontrivial. Shared mutable fields for inbound/outbound packets, device discovery, and serio mapping imply heavy locking/lifetime sensitivity.
- Study notes: `hil_mlc` is the central object; understand its transport callbacks, semaphores, discovery bookkeeping, and how serio devices are mapped from discovered HIL devices.
