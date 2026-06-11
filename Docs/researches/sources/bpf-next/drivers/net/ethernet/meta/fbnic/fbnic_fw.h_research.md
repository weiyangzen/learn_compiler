# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw.h

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw.h`
- Purpose: public firmware/mailbox interface header for the driver, defining mailbox state structs, firmware capability/version state, completion payload unions, message IDs, attribute IDs, version formatting helpers, and exported FW API entry points.
- Important symbols/configuration: `struct fbnic_fw_mbx`, `struct fbnic_fw_cap`, and `struct fbnic_fw_completion` are the key shared state types; `FBNIC_FW_VER_MAX_SIZE`, `FBNIC_FW_LOG_MAX_SIZE`, `FBNIC_FW_MAX_LOG_HISTORY`, and `FBNIC_MBX_RX_TO_SEC` set protocol/storage limits; `fbnic_mk_full_fw_ver_str` encodes the version-string ABI.
- Dependencies: relies on `FBNIC_IPC_MBX_DESC_LEN` and version-field masks from `fbnic_csr.h`; consumers include devlink, ethtool EEPROM support, hwmon/MAC sensor plumbing, and log/debugfs code.
- Integration role: this header is the contract between mailbox implementation and the rest of the driver. It also defines the firmware TLV namespace used by both request builders and response parsers.
- Risks: message/attribute IDs are protocol ABI. Any mismatch with firmware breaks feature negotiation or response parsing. The flexible-array union members in `struct fbnic_fw_completion` require careful allocation sizing by callers.
- Study notes: treat the enums as a protocol catalog. The header plus `fbnic_fw_tlv_parser[]` in `fbnic_fw.c` gives a complete visible map of supported FW interactions.
