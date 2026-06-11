# Research: sources/bpf-next/drivers/input/rmi4/rmi_f03.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f03.c`
- Purpose: RMI Function 03 handler for PS/2 pass-through. It exposes a `serio` port so downstream PS/2 consumers can talk to devices tunneled through an RMI sensor.
- Important symbols: `struct f03_data` stores passthrough state; `rmi_f03_initialize()` parses F03 query registers to discover `device_count` and RX queue depth; `rmi_f03_pt_{write,open,close}()` implement the serio transport; `rmi_f03_attention()` drains output buffers and forwards bytes via `serio_interrupt()`.
- Dependencies: core RMI helpers (`rmi_read*`, `rmi_write*`, IRQ mask management), serio APIs, and the transport-provided `attn_data` fast path in `struct rmi_driver_data`.
- Integration role: this is the bridge used by other RMI GPIO/button functions (`F30`, `F3A`) when they want to overwrite trackstick button state through `rmi_f03_overwrite_button()` and `rmi_f03_commit_buttons()`.
- Risks: queue length is trusted from device queries and used to size stack reads up to the fixed `RMI_F03_QUEUE_LENGTH`; error handling on RX read failure injects `SERIO_TIMEOUT`; button overwrite logic only supports `BTN_LEFT..BTN_MIDDLE`.
- Study notes: pay attention to the dual input path in `attention()` (transport-supplied bytes vs direct register reads) and to the out-of-band button reporting using `PSMOUSE_OOB_EXTRA_BTNS`.
