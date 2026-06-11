# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_sh_mask.h

Source group: `group-001502-021983449132`
Grouped report: `Docs/researches/groups/group-001502-021983449132_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_sh_mask.h`
- Purpose: bitfield metadata for AMD MP/SMU-related registers in an `mp_11_0` family header. It defines `__SHIFT` and `__MASK` macros used to pack/unpack register values.
- Important symbols: very large runs of `MP0_SMN_C2PMSG_32..103` and `MP1_*C2PMSG*` macros expose message registers as full-width 32-bit payloads (`CONTENT_MASK = 0xFFFFFFFFL`, shift `0`). Nontrivial fields appear in `*_ACTIVE_FCN_ID` (`VFID`, `VF`), `*_IH_CREDIT` (`CREDIT_VALUE`, `CLIENT_ID`), `*_IH_SW_INT` (`ID`, `VALID`), `*_IH_SW_INT_CTRL` (`INT_MASK`, `INT_ACK`), `MP1_FIRMWARE_FLAGS`, `MP1_P2CMSG_INTEN/INTSTS`, `MP1_P2SMSG_INTSTS`, `MP1_PUB_CTRL`, and the final `MP1_PMI_3_START/FIFO` definitions.
- Dependencies/configuration: this file is only symbolic metadata; it depends on companion offset/address headers elsewhere to locate registers. The include guard is `_mp_11_0_2_SH_MASK_HEADER`, which is a visible versioning detail worth matching against include sites.
- Integration role: driver code can use these macros to compose MMIO/SMN reads and writes for MP0/MP1 messaging, interrupt crediting, software interrupts, firmware scratch registers, and reset/control paths.
- Risks: the file mixes several naming domains (`MP1_*`, `MP1_SMN_*`, `MP1_PUB_*`) with many repeated full-width message registers, so wrong-prefix use is an obvious maintenance hazard. There are also duplicate-looking concepts across SMN and non-SMN names, and the volume of near-identical macros makes review-by-eye error-prone.
- Study notes: most message registers here are plain 32-bit mailboxes; the fields worth memorizing are the few structured control/status registers. The trailing PMI definitions are isolated and not grouped like the rest, so they deserve extra attention when tracing usage.
