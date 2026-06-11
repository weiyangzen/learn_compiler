# Research: sources/bpf-next/include/uapi/linux/hsi/hsi_char.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hsi/hsi_char.h`
Purpose: Simpler HSI character-device ioctl ABI for RX/TX configuration, reset, PM, and break signaling.
Important symbols: `HSC_*` ioctl helpers and commands, PM/mode/flow/arbitration constants, `hsc_rx_config`, and `hsc_tx_config`.
Dependencies/integration: Includes only `<linux/types.h>`; layered on generic ioctl macros via local wrappers.
Risks/study notes: `HSC_GET_RX`/`GET_TX` are declared with `_IOW`, not `_IOR/_IOWR`, so callers must follow kernel expectations rather than infer direction from the name.
