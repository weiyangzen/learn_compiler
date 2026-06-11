# Research: sources/bpf-next/drivers/macintosh/via-macii.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/via-macii.c`
Purpose: unified ADB driver for Mac II-style VIA-based ADB hardware.

Important symbols/configuration: VIA state bits `ST_CMD`, `ST_EVEN`, `ST_ODD`, `ST_IDLE`; ADB command masks; state machine `enum macii_state`; autopoll bookkeeping `autopoll_devs`, `last_talk_cmd`, `last_poll_cmd`, `srq_asserted`, `bus_timeout`.

Dependencies: classic Mac VIA APIs, IRQs, ADB core.

Integration role: initializes VIA shift-register mode, sends command/reply transactions, performs Talk Register 0 autopolling, and forwards autopoll packets via `adb_input()`.

Risks: heavily timing/protocol dependent; uses a static embedded request for autopoll injection; assumptions about device SRQ behavior are documented as imperfect; reply buffer limited to 16 bytes.

Study notes: unlike CUDA/PMU drivers, autopoll is synthesized by prepending a Talk R0 request into the queue; transceiver state is driven by toggling Port B `ST_*` bits after each byte.
