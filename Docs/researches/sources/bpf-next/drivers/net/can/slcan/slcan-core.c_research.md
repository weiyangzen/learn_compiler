# Research: sources/bpf-next/drivers/net/can/slcan/slcan-core.c

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/slcan/slcan-core.c`
- Main serial-line CAN implementation over TTY line discipline `N_SLCAN`: parses ASCII SLCAN RX (`slcan_bump_*`), encapsulates CAN frames to ASCII (`slcan_encaps()`), manages TTY-backed TX workqueues/command writes, exposes CAN netdev open/close/xmit, and binds/unbinds through `tty_ldisc_ops`.
- Risks/study notes: protocol handling is strict and mostly silent on malformed frames except stats bumps; open path uses `CAN_BITRATE_UNKNOWN` as a deliberate placeholder because SLCAN bitrates are device-command driven, not native CAN bittiming; command transmission shares the same TTY write path as data using `SLF_XCMD`; supported ctrlmodes are minimal (`LISTENONLY`, plus private ethtool flag for error reset on open).
