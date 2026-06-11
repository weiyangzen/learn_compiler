# Research: sources/bpf-next/drivers/bluetooth/hci_mrvl.c

Source group: `group-001075-ce328674e59c`
Grouped report: `Docs/researches/groups/group-001075-ce328674e59c_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_mrvl.c`
- Purpose: Marvell UART/serdev HCI transport with a firmware-download handshake driven by controller “chip version” and “firmware request” packets before normal HCI traffic begins.
- Important symbols: `struct mrvl_data` stores H4 receive state, normal/raw tx queues, firmware flags, and requested fragment length; `mrvl_recv_chip_ver()` and `mrvl_recv_fw_req()` parse custom control packets; `mrvl_load_firmware()` waits for controller-driven chunk requests and feeds raw firmware bytes; `mrvl_setup()` handles helper firmware, baudrate switch, and final firmware; `mrvl_set_baudrate()` supports newer parts where Wi-Fi may preload BT firmware.
- Configuration and match data: OF match table selects `mrvl_proto_8897` vs `mrvl_proto_8997`; custom packet constants `HCI_FW_REQ_PKT`, `HCI_CHIP_VER_PKT`, `MRVL_ACK/NAK/RAW_DATA`, and vendor baudrate opcode `0xFC09`.
- Dependencies: HCI UART core, serdev/OF, firmware loading, and the generic H4 parser extended with Marvell-specific packet types.
- Integration role: Sits between HCI UART and Marvell bootstrap protocol. It blocks or drops received noise until firmware is loaded, services controller chunk requests, and only then transitions into ordinary H4 HCI operation.
- Risks: Firmware transfer is controller-paced and timeout-driven; if request sizes are wrong or the controller stops requesting, loading stalls. State bits gate receive behavior, so misordered events can drop real traffic. The 8997 baudrate path depends on CTS signaling and external Wi-Fi-managed firmware state.
- Study notes: The unusual piece is the `rawq` path: firmware bytes are sent as raw transport data, not HCI packets. Compare `mrvl_proto_8897` and `_8997` to see where bootstrap is firmware-helper-based versus VSC baudrate-based.
