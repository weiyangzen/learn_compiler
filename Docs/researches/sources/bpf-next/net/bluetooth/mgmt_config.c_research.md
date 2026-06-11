# Research: sources/bpf-next/net/bluetooth/mgmt_config.c

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/mgmt_config.c`
Purpose: implements Bluetooth management operations for reading and setting default controller/system configuration TLVs, plus stub runtime-config handlers.

Important symbols/configuration:
- `HDEV_PARAM_U{8,16,32}` and `TLV_SET_*` macros build packed reply structs around `struct mgmt_tlv_hdr`.
- `read_def_system_config()` serializes many `hci_dev` defaults into a fixed packed reply; `def_le_autoconnect_timeout` is converted from jiffies to milliseconds.
- `set_def_system_config()` does a two-pass parse: first validates TLV lengths by type, then writes decoded values back into `hdev`; `def_le_autoconnect_timeout` is converted back with `msecs_to_jiffies()`.
- `read_def_runtime_config()` is currently a no-payload success stub.
- `set_def_runtime_config()` is a reject stub.

Dependencies/integration:
- Depends on kernel Bluetooth mgmt ABI types from `<net/bluetooth/mgmt.h>` and controller state in `struct hci_dev` from `<net/bluetooth/hci_core.h>`.
- Uses `mgmt_cmd_complete()` / `mgmt_cmd_status()` from `mgmt_util.c` to send mgmt replies.

Risks:
- Unsupported TLV types only emit warnings and are ignored; the command still completes successfully.
- Trailing bytes smaller than `sizeof(struct mgmt_tlv)` are silently ignored after the loop exits.
- `set_def_runtime_config()` reports status for `MGMT_OP_SET_DEF_SYSTEM_CONFIG`, not the runtime opcode; that looks like a likely bug.
- Validation is shape/type-length only; there is no semantic range checking for intervals/timeouts.

Study notes:
- The TLV type space is hardcoded twice, so read/write support must stay manually synchronized.
- The odd-looking constants like `0x00012` are still normal hex literals (`0x12`), so they are style noise rather than behavioral differences.
