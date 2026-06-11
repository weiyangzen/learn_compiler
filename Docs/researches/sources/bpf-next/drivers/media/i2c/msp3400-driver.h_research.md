# Research: sources/bpf-next/drivers/media/i2c/msp3400-driver.h

Source group: `group-002140-9bfaa87ae99b`
Grouped report: `Docs/researches/groups/group-002140-9bfaa87ae99b_research.md`

## `sources/bpf-next/drivers/media/i2c/msp3400-driver.h`
- Purpose: Shared internal header for the MSP34xx driver family. It defines operation modes, routing constants, the persistent `struct msp_state`, helper accessors, global module parameters, and cross-file function prototypes.
- Important symbols/configuration: `MSP_CARRIER(freq)` converts carrier frequencies to the chip’s fixed-point register encoding. `MSP_MODE_*` and `OPMODE_*` distinguish audio decoding mode from driver operating strategy. `struct msp_state` captures hardware capabilities, active audio/routing state, V4L2 controls, thread coordination fields, and optional media pads.
- Dependencies: Pulls in public media headers `drv-intf/msp3400.h`, `v4l2-device.h`, `v4l2-ctrls.h`, and `v4l2-mc.h`. The `IS_ENABLED(CONFIG_MEDIA_CONTROLLER)` conditional makes pad storage part of the ABI between this header and the C files.
- Integration role: Defines the data contract between `msp3400-driver.c` and `msp3400-kthreads.c`. Most helper functions in the C files accept `struct i2c_client *` and recover `struct msp_state` using `to_state()`.
- Risks: `MSP_CARRIER(freq)` uses floating-point syntax in a macro comment-described compile-time context; that is acceptable only for constants and is fragile if misused with non-constants. Many state flags are `u8` booleans or plain ints without explicit synchronization semantics, reflecting the driver’s older design.
- Study notes: Reading this header first is useful because it explains which fields are authoritative for mode detection (`std`, `detected_std`, `rxsubchans`, `audmode`, `route_in/out`, `restart`, `watch_stereo`) and which are derived chip-feature flags.
