# Research: sources/bpf-next/net/bluetooth/smp.c

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bluetooth/smp.c`
- Purpose: Linux Bluetooth Security Manager Protocol implementation for LE and BR/EDR Secure Connections. It owns pairing state machines, crypto primitives, key generation/distribution, user-confirmation hooks, and L2CAP SMP channel lifecycle.
- Important symbols: `struct smp_dev` stores per-device OOB/crypto context; `struct smp_chan` stores per-connection pairing/session state. Flags such as `SMP_FLAG_SC`, `SMP_FLAG_INITIATOR`, `SMP_FLAG_WAIT_USER`, `SMP_FLAG_REMOTE_PK` drive the protocol state machine. `SMP_ALLOW_CMD()` gates legal inbound PDUs.
- Crypto layer: Implements LE SC functions `aes_cmac`, `smp_f4/f5/f6/g2/h6/h7` and legacy `smp_e/c1/s1/ah`. Byte-order handling is explicit via `swap_buf()`. `CMAC_MSG_MAX` hard-limits CMAC input size to 80 bytes.
- Integration points: uses kernel crypto APIs (`crypto_shash`, `crypto_kpp`), HCI/L2CAP connection objects, mgmt notifications (`mgmt_user_confirm_request`, `mgmt_new_ltk`, `mgmt_auth_failed`), and address/key stores (`hci_add_ltk`, `hci_add_irk`, `hci_add_link_key`). `smp_register()`/`smp_unregister()` install root SMP L2CAP channels on the device.
- Pairing flow: request/response builders (`build_pairing_cmd`, `build_bredr_pairing_cmd`) derive auth/key-distribution bits from HCI flags. Legacy pairing uses confirm/random/STK exchange; SC pairing adds public-key exchange, DHKey compute, numeric comparison/passkey/OOB handling, DHKey check, and optional cross-transport key derivation.
- Key distribution: `smp_distribute_keys()` sends/receives LTK/IRK/CSRK and handles SC-specific non-distributed generated keys (`SMP_SC_NO_DIST`). Completion triggers `smp_notify_keys()` and teardown.
- Robustness/risk points: heavy state coupling through flags and `allow_cmd` bitmaps; incorrect ordering causes silent protocol aborts. Sensitive material is explicitly freed with `kfree_sensitive`/`memzero_explicit`, but debug key paths are intentionally supported and require careful policy flags. There is explicit legacy fallback logic for SC false positives (`fixup_sc_false_positive`), showing interoperability workarounds.
- Study notes: read in layers: crypto helpers, pairing method selection tables (`gen_method`, `sc_method`), PDU handlers `smp_cmd_*`, then channel registration/teardown. The selftest block at the end is useful as executable spec vectors for all crypto helpers.
