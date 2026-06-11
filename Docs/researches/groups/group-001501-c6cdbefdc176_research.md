## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_default.h`
- Purpose: reset/default-value table for the MP 10.0 SMN-decoded register windows exposed as `mp_SmuMp0_SmnDec` and `mp_SmuMp1_SmnDec`.
- Important symbols: `mmMP{0,1}_SMN_C2PMSG_32_DEFAULT` through `_103_DEFAULT` are all `0x00000000`; interrupt-related defaults `mmMP{0,1}_SMN_IH_CREDIT_DEFAULT`, `mmMP{0,1}_SMN_IH_SW_INT_DEFAULT`, `mmMP{0,1}_SMN_IH_SW_INT_CTRL_DEFAULT` are also zero; MP1 additionally has `mmMP1_SMN_FPS_CNT_DEFAULT`.
- Dependencies: meant to pair with the corresponding offset and shift/mask headers so driver code can combine register location, field layout, and reset state.
- Integration role: this is ABI-like metadata for low-level DRM/SMU code that needs known power-on values when validating firmware handshakes, mailbox state, or register programming.
- Risks and study notes: everything visible here defaults to zero, so any semantic differences come entirely from offsets and masks; the file only covers SMN-decoded MP0/MP1 blocks, not the wider public/CRU register surface visible in the mask header.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_offset.h`
- Purpose: register-offset map for MP 10.0 SMN-decoded mailbox and interrupt registers.
- Important symbols: MP0 message registers are contiguous from `mmMP0_SMN_C2PMSG_32` = `0x0060` to `_103` = `0x00a7`; MP1 mirrors that pattern at `0x0260` to `0x02a7`. Interrupt registers sit at `0x00c1`-`0x00c3` for MP0 and `0x02c1`-`0x02c4` for MP1, with `mmMP1_SMN_FPS_CNT` at `0x02c4`.
- Dependencies: consumers need the matching `*_sh_mask.h` file to interpret bitfields and likely include per-ASIC access helpers elsewhere in the AMD DRM stack.
- Integration role: provides the hard-coded register numbering that SMU/MP mailbox code must use when issuing commands or polling responses through SMN.
- Risks and study notes: `*_BASE_IDX` is uniformly `0`, so indexing flexibility is pushed out to caller code; this file is pure address metadata with no typing or access policy, so including the wrong ASIC revision header would silently redirect MMIO/SMN accesses.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_sh_mask.h`
- Purpose: bitfield definitions for MP 10.0 registers, covering both SMN-decoded mailbox blocks and additional public/CRU-decoded MP blocks visible in this header.
- Important symbols: all `MP{0,1}_SMN_C2PMSG_*__CONTENT_MASK` fields are full-width `0xFFFFFFFFL`; `MP{0,1}_SMN_IH_CREDIT` splits into `CREDIT_VALUE` and `CLIENT_ID`; `MP{0,1}_SMN_IH_SW_INT` and `_CTRL` define valid/id and trigger/ack fields. Later blocks add `MP0_ACTIVE_FCN_ID`, `MP1_FIRMWARE_FLAGS`, `MP1_P2CMSG_*`, `MP1_P2CMSG_INTEN`, `MP1_P2CMSG_INTSTS`, and public `MP1_FPS_CNT`.
- Dependencies: complements offset headers, but this file spans more address blocks than the visible `mp_10_0_offset.h`, so callers must match the right namespace and register family.
- Integration role: enables field extraction/composition in firmware mailbox paths, interrupt signaling, virtualization context selection (`ACTIVE_FCN_ID`), and MP1 host/firmware message exchange.
- Risks and study notes: the same conceptual interrupt registers use different field naming/layout conventions across blocks (`SW_TRIG_MASK` vs `INT_MASK`, SMN vs public `IH_SW_INT` layout), so copy-paste usage across register families is error-prone; most message registers are opaque 32-bit payload slots with no higher-level semantics in this file.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_8_offset.h`
- Purpose: MP 11.0.8-specific SMN register offsets for MP0/MP1 mailbox, interrupt, FPS counter, and extended scratch registers.
- Important symbols: MP0/MP1 `C2PMSG_32`-`103` retain the same contiguous ranges as MP 10.0; interrupt registers remain at `0x00c1`-`0x00c3` and `0x02c1`-`0x02c3`; MP1 adds `mmMP1_SMN_FPS_CNT` at `0x02c4` plus `mmMP1_SMN_EXT_SCRATCH0`-`7` at `0x03c0`-`0x03c7`.
- Dependencies: designed to be used with the matching `mp_11_0_8_sh_mask.h` and whatever SMN access layer selects ASIC-family-specific headers.
- Integration role: captures the register contract for this narrower 11.0.8 variant, especially the added scratch registers used for extra firmware-visible state exchange.
- Risks and study notes: compared with the broader `mp_11_0_offset.h`, this variant omits visible `ACTIVE_FCN_ID`, `PUB_CTRL`, and MMU-decoded PM registers, so code written against one header is not automatically portable to the other even though the mailbox ranges look nearly identical.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_8_sh_mask.h`
- Purpose: bit masks and shifts for the MP 11.0.8 register set.
- Important symbols: `MP{0,1}_SMN_C2PMSG_*__CONTENT_*` remain full-width payload fields; `MP{0,1}_SMN_IH_CREDIT` keeps `CREDIT_VALUE` and `CLIENT_ID`; `MP{0,1}_SMN_IH_SW_INT` uses `ID` at bit 0 and `VALID` at bit 8; `MP{0,1}_SMN_IH_SW_INT_CTRL` uses `INT_MASK`/`INT_ACK`; MP1 adds full-width `EXT_SCRATCH0`-`7` `DATA` fields and `FPS_CNT`.
- Dependencies: directly pairs with `mp_11_0_8_offset.h`; the macro naming assumes caller-side bitfield helpers elsewhere.
- Integration role: defines how firmware mailbox payloads, interrupt signaling, and scratch-register data are packed for this ASIC revision.
- Risks and study notes: this header’s interrupt field layout differs from the MP 10.0 SMN-decoded mask header, so version mix-ups can corrupt interrupt programming while still compiling cleanly; the file is flattened and minimally commented, which makes block boundaries harder to read than in older headers.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_offset.h`
- Purpose: broader MP 11.0.x offset map, including SMN-decoded MP0/MP1 registers and a small MP1 MMU-decoded PM register block.
- Important symbols: MP0/MP1 mailbox ranges still span `C2PMSG_32`-`103`; this file adds `mmMP{0,1}_SMN_ACTIVE_FCN_ID` at `0x00c0`/`0x02c0`, `mmMP1_SMN_PUB_CTRL` at `0x02c5`, `mmMP1_SMN_EXT_SCRATCH0`-`7` at `0x03c0`-`0x03c7`, and absolute SMN addresses `smnMP1_PMI_3_START`, `smnMP1_PMI_3_FIFO`, `smnMP1_PMI_3`.
- Dependencies: expects a matching mask header for field definitions; mixed `mm` and `smn` prefixes imply different access conventions in surrounding code.
- Integration role: centralizes register locations for MP 11 mailbox traffic, interrupt control, virtualization/function selection, public control, scratch exchange, and MP1 PM/MMU interface access.
- Risks and study notes: the include guard is `_mp_11_0_2_OFFSET_HEADER`, not a name derived from the filename, which is a maintainability hazard when multiple 11.0.x variants coexist; the final MMU block uses full SMN addresses rather than the low offset scheme used earlier, so callers must not treat all constants in this header as the same address space.
