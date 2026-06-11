# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-driver.c

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-driver.c`
Purpose: main PCI driver lifecycle: module params, card autodetection, struct initialization, PCI/I/O setup, subdevice loading, stream/control registration, first-open firmware init, and teardown.

Important symbols/configuration:
- Module params control card/tuner/radio selection, TV standard overrides, debug flags, buffer sizing, I2C mode/clock, YUV mode, and device numbering.
- `ivtv_process_options` chooses card/tuner/radio/std from params and PCI IDs.
- `ivtv_process_eeprom` refines Hauppauge detection via `tveeprom`, including PVR-500 dual-unit quirks and optional `newi2c` reopen.
- `ivtv_init_struct1` sets locks, worker thread, waitqueues, VBI/YUV defaults, DMA state.
- `ivtv_init_struct2` derives input counts, VBI sliced size, initial active input/audio mapping from card tables.
- `ivtv_setup_pci` enables PCI, DMA mask, MMIO regions, bus mastering, latency tuning, and a vendor-specific dword at config offset `0x40`.
- `ivtv_load_and_init_modules` probes/registers subdevices via I2C, resolves actual video/audio/muxer subdev pointers, adapts to hardware variants, and programs VBI decoder geometry.
- `ivtv_probe` is the full bind path; `ivtv_init_on_first_open` loads firmware, sets initial routing/frequency/std, enables interrupts, and initializes decoder state if present.
- `ivtv_remove` unwinds capture/decoding, firmware, IRQ worker, streams, I2C, controls, and VBI allocations.

Dependencies/integration:
- Central coordinator for cards, I2C, GPIO, firmware, mailbox, streams, IRQ, routing, controls, VBI, and YUV modules.
- Exports several symbols used by ivtv extensions such as `ivtvfb` and ALSA glue.

Risks:
- Card detection is layered and stateful: params, PCI IDs, EEPROM, and post-probe hardware probing can all alter final behavior.
- Failure handling spans many resources; the staged `goto` cleanup is correct-looking but easy to break in future edits.
- Worker thread is switched to FIFO scheduling, so hangs or excessive work there are high impact.
- Buffer-size params and VBI geometry affect memory layout and compatibility with runtime standard switching.

Study notes:
- Read this file first to understand the subsystem topology.
- The probe path identifies card metadata early, but final hardware truth comes after I2C probing in `ivtv_load_and_init_modules`.
- First-open firmware init is intentionally deferred, so device registration precedes hardware bring-up.
