# Research: sources/bpf-next/include/linux/platform_data/cros_ec_proto.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/cros_ec_proto.h`
- Core protocol-facing platform header for ChromeOS EC devices. It wraps the raw command ABI with kernel-side transport/device abstractions.
- Important symbols: device names (`CROS_EC_DEV_*`), overhead constants (`EC_MAX_REQUEST_OVERHEAD`, `EC_MAX_RESPONSE_OVERHEAD`), `struct cros_ec_command`, `struct cros_ec_device`, `struct cros_ec_platform`, `struct cros_ec_dev`, and helper prototypes like `cros_ec_cmd_xfer()`, `cros_ec_get_next_event()`, and `cros_ec_check_features()`.
- Dependencies: generic device/locking/notifier headers plus `cros_ec_commands.h`. `struct cros_ec_device` embeds transport callbacks, buffers, notifier heads, and cached protocol/event capability state.
- Integration role: this is the glue layer transport drivers and functional EC clients share. It abstracts command submission, packet transport, feature discovery, host sleep/event handling, and child platform-device registration.
- Risks/study notes: `cros_ec_device` is concurrency-heavy and stateful; buffer alignment, `lock`, suspend/wake fields, and event versioning all matter. `event_data` is fixed to the v3 MKBP layout, so readers should watch for assumptions about maximum event payload format.
