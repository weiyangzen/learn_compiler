# Research: sources/bpf-next/drivers/media/i2c/msp3400-kthreads.c

Source group: `group-002140-9bfaa87ae99b`
Grouped report: `Docs/researches/groups/group-002140-9bfaa87ae99b_research.md`

## `sources/bpf-next/drivers/media/i2c/msp3400-kthreads.c`
- Purpose: Implements the MSP34xx family’s background standard-detection and stereo-monitoring logic. It contains three operating models: manual carrier scan for older chips, hardware autodetect for `3410D`-class chips, and autodetect/autoselect for `34xxG`.
- Important symbols/configuration: `msp_stdlist[]` maps autodetect result codes to carrier pairs, human-readable names, and V4L2 standards. `msp3400c_init_data[]` provides demodulator/DSP presets per logical mode. `msp3400c_set_mode()`, `msp3400c_set_carrier()`, and `msp_set_source()` are the core programming helpers. `msp3400c_thread()`, `msp3410d_thread()`, and `msp34xxg_thread()` drive the wake/sleep/restart loop, standard detection, muting during scans, and stereo follow-up. `msp_detect_stereo()` and `msp_set_audmode()` dispatch to opmode-specific implementations.
- Dependencies: Relies on `msp3400-driver.h` state and low-level I/O helpers, V4L2 tuner subchannel/audmode enums, and kthread/freezer infrastructure.
- Integration role: This file is the state machine behind dynamic audio behavior. The main driver wakes the thread on standard/routing/frequency/radio changes; the thread then scans carriers or waits for hardware autodetect, updates `state->mode/std/rxsubchans/nicam_on`, programs the DSP, unmutes audio, and optionally continues periodic stereo/SAP monitoring.
- Risks: The scan loops use magic timing constants (`100 ms`, `200 ms`, `5 s`) and repeated I2C polling, so behavior is timing-sensitive. `msp34xxg_thread()` returns `-1` if restoring ACB fails, which can terminate the kthread permanently. Detection and audmode decisions depend on many legacy heuristics and global module parameters, especially `msp_amsound`, `msp_standard`, and `msp_stereo_thresh`.
- Study notes: The major conceptual split is between pre-G chips, where the driver actively selects carriers and source matrices, and G-family chips, where the hardware can autodetect both standard and audio source and the driver mostly steers policy. `watch_stereo()` is the periodic hook that updates subchannel state and reapplies audio routing when the detected stereo/bilingual condition changes.
