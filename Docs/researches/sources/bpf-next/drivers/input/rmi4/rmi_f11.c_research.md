# Research: sources/bpf-next/drivers/input/rmi4/rmi_f11.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f11.c`
- Purpose: RMI Function 11 2D touch sensor driver. It parses highly variable query layouts, builds a packet map, and reports absolute/relative multitouch data through shared `rmi_2d_sensor` helpers.
- Important symbols: `struct f11_2d_sensor_queries` captures capability bits across many query registers; `f11_2d_construct_data()` computes packet layout; `rmi_f11_get_query_parameters()` walks optional query blocks; `rmi_f11_finger_handler()` decodes finger states and reports MT events.
- Dependencies: Linux input/MT APIs, DT/platform sensor data (`rmi_2d_sensor_of_probe`), `rmi_2d_sensor_*` processing/reporting helpers, transport `attn_data`, and RMI control/data register access.
- Integration role: this is the older Synaptics 2D sensor path, translating firmware-described packets into the generic in-kernel 2D sensor abstraction and IRQ mask programming.
- Risks: `rmi_f11_config()` writes control registers back to `fn->fd.query_base_addr` instead of `control_base_addr`, which looks like a direct address bug in visible code; packet parsing depends on correct query interpretation and partial attention payloads intentionally truncate finger processing to “complete” objects only.
- Study notes: the file is mostly query-schema logic; the actual event path is compact once `sensor->data_pkt` pointers are constructed. The `has_acm` path also changes expected attention size.
