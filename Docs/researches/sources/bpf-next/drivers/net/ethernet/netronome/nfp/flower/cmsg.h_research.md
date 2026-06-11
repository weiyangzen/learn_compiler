# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/cmsg.h

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/cmsg.h`
- Purpose: shared ABI/header file for flower action encoding, key/mask payload layouts, and control-message formats/helpers.
- Important symbols/configuration:
  - Layer bit definitions (`NFP_FLOWER_LAYER_*`, `...LAYER2_*`) and action opcodes (`NFP_FL_ACTION_OPCODE_*`).
  - Hard limits: `NFP_FL_MAX_A_SIZ`, geneve option maxima, `NFP_FLOWER_WORKQ_MAX_SKBS`, `NFP_FL_REPLY_TIMEOUT`.
  - Structs define firmware-facing action records, key payload records, tunnel payload records, and control-message bodies.
  - Inline helpers convert between internal/physical/PCIe port IDs and `net_device` tunnel kinds.
- Dependencies:
  - Pulls in networking tunnel headers and NFP app/CPP types.
- Integration role:
  - Canonical ABI description consumed by `action.c`, `cmsg.c`, conntrack key assembly, and flower main code.
- Risks:
  - This is firmware ABI surface: layout, sizes, endian fields, and opcode values must remain stable.
  - Several helpers encode port/type fields via `FIELD_PREP`; bit allocation changes would cascade widely.
- Study notes:
  - Treat this as the schema file for flower offload.
  - The commented bitfield diagrams are useful for matching compile helpers in `conntrack.c` and flow encoding elsewhere.
