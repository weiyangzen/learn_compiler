# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cpt_hw_types.h

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cpt_hw_types.h`
- Purpose: hardware register map and packed ABI definitions for OcteonTX CPT.
- Important symbols: PCI IDs, PF/VF BAR/register offset macros, completion/error enums, instruction/result unions `otx_cpt_inst_s` and `otx_cpt_res_s`, and many bitfield register unions for queue/interrupt programming.
- Dependencies: Linux integer types and endianness bitfield layout macros.
- Integration role: this is the binary contract between driver code and CPT hardware; PF/VF control paths and request manager both encode/decode these layouts.
- Risks: heavy use of endian-sensitive bitfields and documented alignment assumptions; any mismatch in host endianness handling or struct use would corrupt on-wire/on-device format.
- Study notes: `otx_cpt_inst_s` and `otx_cpt_res_s` are the most important ABI structures for request submission/completion.
