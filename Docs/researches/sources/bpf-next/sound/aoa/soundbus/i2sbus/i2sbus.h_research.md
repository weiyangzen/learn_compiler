# Research: sources/bpf-next/sound/aoa/soundbus/i2sbus/i2sbus.h

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/aoa/soundbus/i2sbus/i2sbus.h`
- Purpose: private shared header for the Apple I2S soundbus implementation.
- Important symbols/config: `struct i2sbus_control` owns the controller-local device list; `struct dbdma_command_mem` tracks coherent ring memory plus `running/stopping` flags; `struct pcm_info` stores per-direction ALSA/DBDMA state; `struct i2sbus_dev` is the main bus object with MMIO mappings, resources, interrupts, codec list hooks, format/rate, PMF control functions, and locks.
- Dependencies/integration: includes ALSA PCM, PowerMac PMF/DBDMA, `interface.h`, and generic `soundbus.h`; exports the control-plane functions, PCM helpers, IRQ handlers, and codec attach/detach entry points used across `core.c` and `pcm.c`.
- Risks/study notes: several behaviors are encoded as shared mutable flags in `pcm_info` and `i2sbus_dev`, so cross-file reasoning requires following lock domains (`low_lock` vs `lock`) carefully; resource arrays are fixed at three entries and keyed by the enum order.
