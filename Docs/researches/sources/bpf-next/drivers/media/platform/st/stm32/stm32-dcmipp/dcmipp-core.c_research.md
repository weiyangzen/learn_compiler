# Research: sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-core.c

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-core.c`
- Purpose: top-level DCMIPP platform driver and topology orchestrator. It instantiates internal entities, wires media links, manages async binding to an upstream sensor/bridge, and fans out the shared IRQ.
- Important symbols: `struct dcmipp_pipeline_config` describes per-SoC topologies; `stm32mp13_pipe_cfg` and `stm32mp25_pipe_cfg` define entity sets and links. `dcmipp_create_subdevs`, `dcmipp_create_links`, `dcmipp_graph_init`, and notifier callbacks drive media graph construction.
- Dependencies: V4L2/media device core, async notifier, clocks/reset/runtime PM, DCMIPP common helpers, and per-entity init/release entry points.
- Integration role: root of the DCMIPP subsystem. It chooses MP13 vs MP25 configuration from OF match data, creates the internal input/byteproc/capture chain, links an external subdev into the input entity, and registers subdev nodes/media device.
- Risks: the shared-IRQ fanout depends on every entity setting `handler`/`thread_fn` consistently. Bus-type probing in `dcmipp_graph_notify_bound()` tries multiple endpoint bus types until parse succeeds; correctness depends on V4L2 fwnode parsing behavior. The visible mismatch around `handler_ret` vs `struct dcmipp_ent_device` is especially relevant here because this file reads/writes that field.
- Study notes: read this file first when learning DCMIPP. It gives the architecture and shows that the “driver” is really a composed media pipeline, not one single capture block.
