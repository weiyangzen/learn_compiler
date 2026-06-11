# Research: sources/bpf-next/net/bluetooth/sco.c

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/sco.c`
Purpose: SCO/eSCO socket implementation for Bluetooth audio-style synchronous connections, including connection management, socket API, defer-accept handling, codec selection, and HCI callback integration.

Important symbols/configuration:
- Module param: `disable_esco`.
- `struct sco_conn`: wraps `hci_conn`, socket pointer, delayed timeout work, MTU, refcount.
- `struct sco_pinfo`: socket-private addresses, flags, voice setting, selected codec, and `sco_conn`.
- Connection flow:
  - `sco_connect()`, `sco_conn_add/del`, `sco_chan_add/del`, `sco_conn_ready()`.
  - HCI callbacks `sco_connect_cfm`, `sco_disconn_cfm`, incoming indication `sco_connect_ind`.
- Socket ops implement bind/connect/listen/accept/send/recv/shutdown/release plus Bluetooth-specific sockopts (`BT_DEFER_SETUP`, `BT_VOICE`, `BT_PKT_STATUS`, `BT_CODEC`, etc.).

Dependencies/integration:
- Uses HCI routing/connection APIs (`hci_get_route`, `hci_connect_sco`, `hci_send_sco`, callbacks).
- Hooks into generic Bluetooth socket framework and procfs/debugfs registration.
- Codec support depends on controller offload capabilities and `hdev->get_data_path_id`.

Risks:
- Refcounting between `sco_conn`, `hci_conn`, and socket is nontrivial; several helpers exist only to avoid UAF on racing disconnects/timeouts.
- Some getters/setters temporarily drop the socket lock while inspecting `hdev` codec lists; call sequencing assumes underlying objects stay valid.
- Deferred accept (`BT_CONNECT2`) is stateful and tied to first `recvmsg()`.

Study notes:
- SCO differs from RFCOMM by being packet-oriented and directly backed by HCI SCO/eSCO links rather than L2CAP.
- The code carefully supports both classic SCO and eSCO/transparent-airmode variants, with capability checks before use.
