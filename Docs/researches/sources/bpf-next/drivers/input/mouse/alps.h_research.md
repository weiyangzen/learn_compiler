# Research: sources/bpf-next/drivers/input/mouse/alps.h

Source group: `group-002025-f01c4201f527`
Grouped report: `Docs/researches/groups/group-002025-f01c4201f527_research.md`

## `sources/bpf-next/drivers/input/mouse/alps.h`
- Purpose: Shared protocol definitions and private driver state for the ALPS PS/2 implementation.
- Important symbols/configuration: Protocol version constants `ALPS_PROTO_V1..V9`; packet/coordinate macros for V7 and SS4/V8 decoding; `struct alps_protocol_info`, `struct alps_model_info`, `struct alps_nibble_commands`, `struct alps_fields`, and `struct alps_data`; quirk flag `ALPS_QUIRK_TRACKSTICK_BUTTONS`.
- Dependencies: Exposes Linux MT types via `<linux/input/mt.h>` and assumes `struct psmouse`/`struct input_dev` from included users. `alps.c` relies on these layout contracts for function pointers, packet staging buffers, timers, and cached device characteristics.
- Integration role: Acts as the internal ABI between detection/init code and per-protocol decode/report logic; many macros encode on-wire packet fields directly, so header correctness affects runtime parsing.
- Risks/study notes: Macro-heavy bit extraction is difficult to validate by inspection; `struct alps_data` is the key object to understand lifecycle, because it holds both hardware capabilities and live parser state (`multi_packet`, `second_touch`, `timer`, function pointers).
