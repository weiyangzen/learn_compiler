# Research: sources/bpf-next/drivers/soc/aspeed/aspeed-lpc-ctrl.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/aspeed/aspeed-lpc-ctrl.c`
- Purpose: misc-device driver that controls ASPEED LPC firmware/memory windows and exposes an mmap-able reserved memory region.
- Important symbols: `struct aspeed_lpc_ctrl`; ioctls `ASPEED_LPC_CTRL_IOCTL_GET_SIZE` and `ASPEED_LPC_CTRL_IOCTL_MAP`; HICR5/HICR6/HICR7/HICR8 programming defines the host-to-BMC mapping.
- Dependencies/config: syscon regmap from parent LPC node, optional reserved memory and host flash DT references, optional AST2600 SCU regmap for FWH2AHB, clock enable, miscdevice.
- Integration role: userspace-facing control plane for host firmware and memory access over LPC.
- Risks: mappings are security-sensitive; ioctl validation is careful but userspace still directly controls host-visible windows; `file_aspeed_lpc_ctrl()` and `file->private_data` usage are subtle because the ioctl also casts `file->private_data` to `struct device *`.
- Study notes: the code documents HICR7/HICR8 bit semantics well; understanding those comments is key to the mapping model.
