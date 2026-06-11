# Research: sources/bpf-next/drivers/bluetooth/hci_ag6xx.c

Source group: `group-001074-5708da9d71c6`
Grouped report: `Docs/researches/groups/group-001074-5708da9d71c6_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_ag6xx.c`
- Purpose: HCI UART protocol driver for Intel AG6xx devices, including manufacturing-mode firmware patching from Intel `.bddata` and `.pbn` files.
- Important symbols/config:
  - `struct ag6xx_data`: RX skb plus TX queue.
  - `struct pbn_entry`: on-file patch entry format `{ addr, plen, data[] }`.
  - H4 integration: `ag6xx_recv_pkts[]`, `ag6xx_recv()`, `ag6xx_enqueue()/dequeue()`.
  - Firmware write helper `intel_mem_write()` sends vendor opcode `0xfc8e` in max 247-byte fragments.
  - `ag6xx_setup()` drives full initialization: enter manufacturing mode, read/check Intel version, optionally apply bddata, optionally apply PBN patch list until sentinel address `0xffffffff`, then exit manufacturing mode with reset.
- Dependencies/integration:
  - Built on `hci_uart` and Intel helper API from `btintel.h` (`btintel_enter_mfg`, `btintel_read_version`, `btintel_exit_mfg`, etc.).
  - Uses firmware loader for Intel naming conventions derived from version fields.
  - Registers as `HCI_UART_AG6XX` protocol via `hci_uart_register_proto()`.
- Risks:
  - Firmware filename construction is version-sensitive; unsupported `hw_platform`/`hw_variant` hard-fails.
  - PBN parsing depends on trusted lengths and a terminator entry; malformed files can stop patching early.
  - `patched` flag affects `btintel_exit_mfg()` behavior, so partial failures may matter operationally.
- Study notes:
  - This driver is more than framing: `setup()` is the core logic.
  - Compare its UART transport logic with `hci_ath.c`/`hci_aml.c`; AG6xx is mostly standard H4 plus Intel-specific manufacturing commands.
