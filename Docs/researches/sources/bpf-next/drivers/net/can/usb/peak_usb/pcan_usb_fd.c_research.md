# Research: sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_fd.c

Source group: `group-002363-a6ac78982fb6`
Grouped report: `Docs/researches/groups/group-002363-a6ac78982fb6_research.md`

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_fd.c`
- **Purpose:** Backend for newer PEAK FD-capable devices (`PCAN-USB FD`, `PCAN-USB Pro FD`, `PCAN-Chip USB`, `PCAN-USB X6`) using the uCAN/PUCAN message format and larger USB command/data buffers.
- **Important symbols/config:** Firmware info struct `pcan_ufd_fw_info`, shared-interface state `struct pcan_usb_fd_if`, per-channel state `struct pcan_usb_fd_device`, extended commands (`PCAN_UFD_CMD_*`), calibration/overrun message types, clock table `pcan_usb_fd_clk_freq[]`, and exported adapter descriptors.
- **Key logic:** `pcan_usb_fd_send_cmd()` streams command collections, including low-speed packet splitting; `pcan_usb_fd_build_restart_cmd()` composes multi-command restart sequences; decode path handles CAN/CAN FD RX, status, error, calibration timestamps, and overruns; encode path emits `struct pucan_tx_msg`.
- **Dependencies/integration:** Builds on `peak_usb_core` plus `pcan_usb_pro.h`; uses `linux/can/dev/peak_canfd.h` types/macros for the PUCAN protocol. Shared `usb_if` state coordinates timestamps and open-count across sibling channels.
- **Risks:** First channel owns shared allocations and later siblings borrow pointers, so sibling lifetime rules matter; clock-domain selection assumes adapter clock matches a fixed table; decode path trusts embedded record sizes/types from device firmware.
- **Study notes:** FD and non-FD paths share one encoder; CAN FD support is detected from SKB type, while ISO/non-ISO mode is negotiated from firmware major version.
