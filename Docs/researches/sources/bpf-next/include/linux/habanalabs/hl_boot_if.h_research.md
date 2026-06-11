# Research: sources/bpf-next/include/linux/habanalabs/hl_boot_if.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/habanalabs/hl_boot_if.h`
- Purpose: HabanaLabs boot-time firmware communication ABI for status/error registers, firmware descriptor/message formats, binning info, and command/status handshakes.
- Important symbols/config: boot error/status enums and bit masks, `struct cpu_dyn_regs` register map, descriptor/message magic/version macros, `struct lkd_fw_binning_info`, legacy `comms_desc_header`, current `comms_msg_header`, `struct lkd_fw_comms_desc`, `struct lkd_fw_comms_msg`, command/status enums (`comms_cmd`, `comms_sts`), packed `comms_command` and `comms_status`, and component-version structs.
- Dependencies/integration: shared with firmware and referenced by CpuCP interface code; establishes host-visible scratch/register protocol and FW-loading flow.
- Risks: comments explicitly warn to consider ABI when changing sizes/order; several structures are versioned/legacy-compatible and must coexist; many bitfields are “for FW use” and endian-sensitive.
- Study notes: the command/status protocol documents a race-free boot communication sequence (`RST_STATE` -> `PREP_DESC` -> `DATA_RDY` -> `EXEC` style flow).
