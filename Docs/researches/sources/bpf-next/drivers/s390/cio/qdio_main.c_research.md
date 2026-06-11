# Research: sources/bpf-next/drivers/s390/cio/qdio_main.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/qdio_main.c`
- Purpose: main QDIO runtime: SIGA operations, queue inspection, establish/activate/shutdown, interrupt handling, and public buffer enqueue APIs.
- Important symbols: `qdio_int_handler`, `qdio_establish`, `qdio_activate`, `qdio_shutdown`, `qdio_allocate/free`, `qdio_inspect_input_queue`, `qdio_add_bufs_to_input_queue`, `qdio_add_bufs_to_output_queue`, `qdio_start_irq`, `qdio_stop_irq`.
- Dependencies: QDIO structures/macros from `qdio.h`, setup/debug/thinint helpers, CCW device APIs, CIWs from sense ID, and low-level SIGA assembly.
- Integration role: runtime engine above generic CCW I/O; it establishes queues via CCWs, then runs steady-state producer/consumer logic via SLSB/SIGA or QEBSM.
- Risks: state machine is spread across IRQ states and queue ownership bits; busy-bit retry policy in `qdio_kick_outbound_q()` can delay callers for seconds. Activation errors route through the input handler as `error_handler`.
- Study notes: separate the lifecycle into allocate -> establish -> activate -> queue operations -> shutdown/free; most confusion comes from mixing those phases.
