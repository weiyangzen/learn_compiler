# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_adminq_cmd.h

Source group: `group-002486-f3fefd69e9fd`
Grouped report: `Docs/researches/groups/group-002486-f3fefd69e9fd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_adminq_cmd.h`
- Purpose: firmware/software ABI header for the i40e Admin Queue. It defines opcode numbers, per-command descriptor layouts, indirect buffer layouts, version gates, and bitfields shared by driver and NIC firmware.
- Important symbols/configuration: `enum i40e_admin_queue_opc` is the top-level command map; `I40E_FW_API_VERSION_*` and minor-version feature macros gate behavior; `I40E_CHECK_STRUCT_LEN` / `I40E_CHECK_CMD_LENGTH` enforce exact on-wire sizes, especially the 16-byte direct descriptor payload rule.
- Key structures: command payloads for queue shutdown, MAC read/write, switch/VSI/VEB management, PHY/link control, NVM, LLDP/DCB, RSS, cloud filters, Tx scheduler, DDP, debug, and VF/PF messaging. `struct i40e_aqc_vsi_properties_data` is especially central because it carries large VSI configuration state.
- Dependencies: `linux/net/intel/libie/adminq.h` for the base AQ descriptor ABI, plus kernel endian/types/bit helpers. Many fields are explicitly `__le16/__le32`, so callers must always convert endianness.
- Integration role: this header is the contract consumed by wrapper code such as `i40e_common.c`; those functions populate these structs and submit them through `i40e_asq_send_command*`.
- Risks: ABI breakage if packing/length changes; duplicated/overlapping bit definitions require careful opcode-specific interpretation; some comments note historical layout issues and firmware/compiler sensitivity; one field explicitly warns that IPv6 bytes are big-endian in the spec.
- Study notes: read it by opcode family, then pair each struct with the wrapper functions that use it. The compile-time length checks are as important as the fields themselves.
