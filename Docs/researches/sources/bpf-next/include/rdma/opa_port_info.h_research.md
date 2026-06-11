# Research: sources/bpf-next/include/rdma/opa_port_info.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/opa_port_info.h`
- Purpose: packed definition of the OPA `PortInfo` attribute plus its field masks and related constants.
- Important symbols: large set of OPA mode/reason/speed/width constants, `enum port_info_field_masks`, `struct opa_port_states`, `struct opa_port_state_info`, and `struct opa_port_info`.
- Dependencies: `rdma/opa_smi.h`; uses OPA constants like `OPA_MAX_VLS`.
- Integration role: models the on-wire OPA SMA `PortInfo` payload, including bitfield-packed administrative and operational state, capabilities, link parameters, buffers, IP addressing, and neighbor information.
- Risks: this is wire-format code. Packing, bit masks, reserved fields, and endianness must match spec exactly. Many fields are multiplexed inside single bytes/words, so helper misuse can silently corrupt admin state.
- Study notes: pair this file with `iba.h`-style accessors when studying real readers/writers. The raw struct exists, but many members still need mask-based interpretation.
