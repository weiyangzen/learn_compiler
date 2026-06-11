# Research: sources/bpf-next/drivers/net/can/usb/kvaser_usb/kvaser_usb.h

Source group: `group-002362-6373b3e46757`
Grouped report: `Docs/researches/groups/group-002362-6373b3e46757_research.md`

## `sources/bpf-next/drivers/net/can/usb/kvaser_usb/kvaser_usb.h`
- Purpose: shared interface contract for the Kvaser USB driver family, covering shared device state, per-channel state, ops dispatch, quirks, capabilities, and timestamp helpers.
- Important symbols: `struct kvaser_usb` is the USB-device aggregate; `struct kvaser_usb_net_priv` is per-CAN-channel state with flexible-array TX contexts; `struct kvaser_usb_dev_ops` is the backend vtable used by core; `struct kvaser_usb_dev_cfg` packages CAN clock/timestamp frequency/bittiming constants.
- Important configuration/constants: `KVASER_USB_MAX_RX_URBS`, `KVASER_USB_MAX_TX_URBS`, `KVASER_USB_MAX_NET_DEVICES`, quirk bits (`HAS_SILENT_MODE`, `HAS_TXRX_ERRORS`, `IGNORE_CLK_FREQ`), capability bits (`BERR_CAP`, `EXT_CAP`, `HYDRA_CAP_EXT_CMD`).
- Dependencies: Linux USB, SocketCAN, devlink, completions, and backend implementations exported as `kvaser_usb_hydra_dev_ops` / `kvaser_usb_leaf_dev_ops`.
- ABI/tooling-relevant details: `struct kvaser_usb_busparams` is the shared nominal/data bittiming wire layout; inline timestamp converters interpret 48-bit and 64-bit firmware timestamps using `cfg->timestamp_freq`.
- Risks/study notes: the core assumes backend-specific `dev_frame_to_cmd()` and RX callback semantics line up with `max_tx_urbs`, echo indexing, and timestamp frequency; bad `cfg->timestamp_freq` or wrong backend clock selection will silently skew hardware timestamps.
