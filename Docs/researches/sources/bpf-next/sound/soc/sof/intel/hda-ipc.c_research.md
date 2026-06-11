# Research: sources/bpf-next/sound/soc/sof/intel/hda-ipc.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-ipc.c`
- Purpose: generic HDA IPC transport for cAVS 1.5-style platforms, plus generic IPC4 transport support, mailbox offset helpers, and IRQ/status dump utilities.
- Important symbols: send paths `hda_dsp_ipc_send_msg()` and `hda_dsp_ipc4_send_msg()`; IRQ threads `hda_dsp_ipc_irq_thread()` and `hda_dsp_ipc4_irq_thread()`; reply helper `hda_dsp_ipc_get_reply()`; busy check `hda_ipc4_tx_is_busy()`; mailbox/window helpers and dump helpers.
- Dependencies: uses HDA register definitions, tracepoints, SOF IPC core, HDA delayed D0I3 work scheduling, and telemetry dump hooks for IPC4.
- Integration role: shared HDA platforms use this as the default IPC transport unless overridden by sideband-IPC variants like `cnl.c`.
- Risks/study notes: special-case reply synthesis for `PM_CTX_SAVE` and `PM_GATE` avoids mailbox reads after memory windows power off; IPC4 path queues one delayed message when TX is busy; `hda_check_ipc_irq()` also handles CLDMA completion wakeups, not just mailbox IPC.
