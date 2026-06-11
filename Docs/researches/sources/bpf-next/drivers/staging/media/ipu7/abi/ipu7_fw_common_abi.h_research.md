# Research: sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_common_abi.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/abi/ipu7_fw_common_abi.h`
- Purpose: shared low-level ABI types for addresses, versions, TLVs, generic message headers, error blocks, log records, and queue IDs.
- Important symbols: `ia_gofo_addr_t`, `struct ia_gofo_version_s`, `struct ia_gofo_tlv_header`, `struct ia_gofo_msg_header`, `struct ia_gofo_msg_err`, `enum ia_gofo_msg_err_general`.
- Dependencies: `<linux/types.h>`.
- Integration role: foundation for both boot ABI and runtime message ABIs; all higher-level structs build on these TLV and error conventions.
- Risks: header guard has a typo (`IPU7_FW_COMMOM_ABI_H`) but is self-consistent; all packed structs assume firmware-compatible endianness and no padding.
- Study notes: understand this file before reading `ipu7_fw_isys_abi.h` or `ipu7_fw_msg_abi.h`; it defines the common wire grammar.
