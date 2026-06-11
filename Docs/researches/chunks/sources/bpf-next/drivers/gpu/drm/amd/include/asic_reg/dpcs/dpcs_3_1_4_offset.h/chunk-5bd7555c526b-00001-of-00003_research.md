## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`

**Purpose:**  
This is a generated-style AMD GPU register offset header for DPCS 3.1.4 blocks. It maps symbolic register names to numeric indirect-register offsets for DPCS system, lane, raw lane, raw AON lane, and replicated “X” address spaces. The visible chunk is pure preprocessor data: no functions, structs, enums, or runtime logic.

**Important Symbols / Configuration:**  
The file is guarded by `_dpcs_3_1_4_OFFSET_HEADER` and uses `#define` constants such as `ixDPCSSYS_CR0_SUP_DIG_IDCODE_LO 0x0000`. Major visible groups include:

- `DPCSSYS_CR0_*`: first CR instance, including `SUP`, `LANE0`-`LANE3`, `RAWCMN`, `RAWLANE0`-`RAWLANE3`, `RAWAONLANE0`-`RAWAONLANE3`, and generic `LANEX`/`RAWLANEX`/`RAWAONLANEX` aliases.
- `DPCSSYS_CR1_*`: second CR instance begins after the CR0 table and repeats the same offset layout pattern; visible chunk ends partway through `CR1_LANE1`.
- Offset regions are highly regular: supervisor registers start near `0x0000`, physical lanes around `0x1000`-`0x13ff`, raw common at `0x2000`, raw lanes at `0x3000`-`0x33ff`, raw AON lanes at `0x4000`-`0x4351`, generic AON lane at `0x7000`, `SUPX` at `0x8000`, generic lane at `0x9000`, and generic raw lane at `0xe000`.

**Dependencies:**  
There are no include dependencies in the visible chunk. Consumers must include this header and combine these offsets with the AMDGPU register access machinery elsewhere. Bit fields, masks, shifts, base address handling, and actual read/write helpers are not present in this chunk.

**Integration Role:**  
This header provides ABI/binary-tooling-relevant numeric constants for hardware register addressing. Driver code can refer to stable symbolic names instead of hard-coded offsets when programming PLLs, TX/RX lane power states, adaptation controls, calibration/status registers, interrupt controls, DCC controls, and analog override/status paths.

**Risks:**  
The main risk is offset accuracy: a wrong constant can cause reads/writes to target the wrong hardware register. The repeated lane patterns reduce readability and make manual edits dangerous. Some lane groups differ visibly: for example `LANE0` and `LANE3` in CR0 expose fewer RX-related registers than `LANE1` and `LANE2` in this chunk, so assuming all lane blocks are identical would be unsafe. The chunk is incomplete, ending during the CR1 table, so full CR1 coverage cannot be verified here.

**Study Notes:**  
Treat this as generated register-map source, not handwritten logic. Useful review strategies are pattern checks across CR instances and lane numbers, verifying offset strides such as `LANE1` at `0x1100`, `LANE2` at `0x1200`, and raw lanes at `0x3100`, `0x3200`, etc. Pair this file with the corresponding mask/shift header, if present elsewhere, to understand register field semantics.
