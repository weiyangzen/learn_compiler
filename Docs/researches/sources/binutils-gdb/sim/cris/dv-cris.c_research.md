# Research: sources/binutils-gdb/sim/cris/dv-cris.c

Source group: `group-000606-f1ae2e8a2494`
Grouped report: `Docs/researches/groups/group-000606-f1ae2e8a2494_research.md`

## `sources/binutils-gdb/sim/cris/dv-cris.c`
- Purpose: generic CRIS virtual interrupt device for the simulator. It accepts events on an `"int"` input port, translates them to CRIS interrupt vectors, and repeatedly schedules delivery until the CPU accepts the interrupt.
- Important symbols: `cris_ports` exposes the `"int"` port; `struct cris_vec_tr` stores port-value to vector mappings; `enum cris_multiple_ints` and `struct cris_hw` hold policy/state; `deliver_cris_interrupt`, `cris_port_event`, and `cris_finish` are the core routines; `dv_cris_descriptor[]` registers the device family.
- Configuration: `vec-for-int` is an array of `(port value, vector)` pairs; `multiple-int` controls collisions when a new interrupt arrives before a pending one is delivered, with modes `"abort"`, `"ignore_previous"`, or a fixed vector number.
- Dependencies: simulator hardware/event APIs from `sim-main.h` and `hw-main.h`, especially `hw_event_queue_schedule`, property readers, port registration, and the CPU hook `CPU_CRIS_DELIVER_INTERRUPT(cpu)`.
- Integration role: this device is the bridge from other simulated devices into CRIS CPU interrupt delivery. It assumes processor 0 and stores only one pending vector at a time.
- Risks: explicitly documents a workaround for a simulator event-queue bug by increasing reschedule delta when time appears stuck; that logic is stateful and global via static locals. Multiple pending interrupts are intentionally lossy/policy-driven rather than queued. SMP is not supported.
- Study notes: read `cris_port_event` first for policy, then `deliver_cris_interrupt` for retry behavior. The property parsing in `cris_finish` defines most of the device’s externally visible behavior.
