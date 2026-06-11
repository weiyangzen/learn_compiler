# Research: sources/bpf-next/net/bluetooth/hci_debugfs.c

Source group: `group-004031-b2fce453845f`
Grouped report: `Docs/researches/groups/group-004031-b2fce453845f_research.md`

## `sources/bpf-next/net/bluetooth/hci_debugfs.c`
- Purpose: debugfs surface for inspecting and tuning HCI device state. It exposes controller capabilities, connection/address/key databases, timing/security knobs, BR/EDR/LE parameters, selected quirks, and a few active control operations such as DUT mode and vendor diagnostics.
- Important symbols: macro generators `DEFINE_QUIRK_ATTRIBUTE` and `DEFINE_INFO_ATTRIBUTE`; creation entry points `hci_debugfs_create_common`, `hci_debugfs_create_bredr`, `hci_debugfs_create_le`, `hci_debugfs_create_conn`, `hci_debugfs_create_basic`; writable setters such as `conn_info_*`, `idle_timeout`, `sniff_*`, `rpa_timeout`, `conn_*_interval`, `supervision_timeout`, key-size bounds, `auth_payload_timeout`, plus toggle handlers like `force_static_address`, `force_no_mitm`, `force_bredr_smp`, `dut_mode`, `vendor_diag`.
- Dependencies: debugfs/seq helpers, `hci_core.h` internals, `smp_force_bredr`, and direct access to device lists and key stores maintained in `hci_core.c`. Many readers use `hci_dev_lock`; key-related readers use RCU.
- Integration role: purely an engineering/diagnostic interface. It mirrors internal lists such as `accept_list`, `reject_list`, `le_conn_params`, IRKs/LTKs, inquiry cache, and advertising/identity state, making it a useful map of which `hci_dev` fields are expected to be live and user-tunable.
- Risks: although debugfs is developer-facing, many files mutate real controller policy or host security behavior. Several writes are gated on power state (`HCI_UP`, `hdev_is_powered`) or sync command execution, but misuse can still change pairing strength, address identity behavior, or controller diagnostic state.
- Study notes: validation ranges here are a good summary of expected parameter domains. Also note the capability-gated file creation: BR/EDR Secure Connections, SSP, LE support, sniff support, and vendor callbacks determine which knobs exist at runtime.
