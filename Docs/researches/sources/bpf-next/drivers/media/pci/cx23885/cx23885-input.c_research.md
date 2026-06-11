# Research: sources/bpf-next/drivers/media/pci/cx23885/cx23885-input.c

Source group: `group-002160-3a62a137c7c1`
Grouped report: `Docs/researches/groups/group-002160-3a62a137c7c1_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-input.c`
- Purpose: rc-core integration for infrared receive, using a V4L2 IR subdevice as the hardware backend.
- Important symbols/configuration: event ingestion `cx23885_input_process_measurements`; worker-facing handler `cx23885_input_rx_work_handler`; lifecycle `cx23885_input_init`, `_fini`, `_ir_start`, `_ir_stop`; per-board protocol setup in `_ir_start`.
- Dependencies: rc-core, V4L2 subdev IR API, workqueues scheduled by `cx23885-ir.c`.
- Integration role: converts raw IR events from the subdevice into rc-core raw events, registers a Linux remote-control input device, and selects keymaps/protocol assumptions per supported board.
- Risks: board support is explicit and conservative, so unsupported-but-similar boards are ignored; overrun recovery toggles subdevice state and depends on `ir_input_stopping` to avoid races; different boards use different timing/filter assumptions that are hardcoded.
- Study notes: there are two major RX parameter profiles visible: Hauppauge/DVBSky-style pulse-width baseband and NEC-style pulse-width with carrier constraints; `cx23885_input_fini` always shuts hardware down before unregistering rc-core state.
