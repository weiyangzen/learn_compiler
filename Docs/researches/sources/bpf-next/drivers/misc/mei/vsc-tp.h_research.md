# Research: sources/bpf-next/drivers/misc/mei/vsc-tp.h

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/vsc-tp.h`
- Purpose: public header for the VSC transport layer API.
- Important symbols: command IDs `VSC_TP_CMD_WRITE/READ/ACK/NACK/BUSY`, opaque `struct vsc_tp`, callback typedef `vsc_tp_event_cb_t`, exported transfer/reset/IRQ functions.
- Dependencies: Linux integer types only.
- Integration role: interface consumed by `platform-vsc.c` and `vsc-fw-loader.c`.
- Risks: header comment says event callback runs in interrupt context and payload validity is transient, but current implementation in `vsc-tp.c` dispatches through workqueue context with no payload argument.
- Study notes: use the C file, not the comment alone, to understand actual callback semantics in this tree snapshot.
