# Research: sources/bpf-next/sound/drivers/serial-generic.c

Source group: `group-004214-4c7f90a8a739`
Grouped report: `Docs/researches/groups/group-004214-4c7f90a8a739_research.md`

## `sources/bpf-next/sound/drivers/serial-generic.c`
- Purpose: generic serial MIDI driver built on the Linux `serdev` bus, exposing one input and one output rawmidi stream over a serial-attached MIDI device.
- Important symbols: `struct snd_serial_generic`, bit indices `SERIAL_MODE_*`/`SERIAL_TX_STATE_*`, `snd_serial_generic_tx_work()`, `snd_serial_generic_receive_buf()`, `snd_serial_generic_ensure_serdev_open()`, `snd_serial_generic_probe()`.
- Dependencies/integration: depends on `serdev_device_*()` APIs, device-tree `current-speed`, ALSA rawmidi ops, and a workqueue-based TX path to avoid direct transmit from callbacks.
- Risks/study notes: `filemode` constants are bit numbers, not masks; receive path checks only `INPUT_OPEN`, not `INPUT_TRIGGERED`, so data can still be queued while trigger is down; TX worker checks `OUTPUT_OPEN` but not `OUTPUT_TRIGGERED`, so already-scheduled output can continue after trigger-off.
