## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

**Purpose:**  
Partial AMDGPU DCN 3.2.1 ASIC register-offset header. It maps symbolic `reg...` names to numeric MMIO/register offsets plus matching `reg..._BASE_IDX` macros. The visible chunk is pure preprocessor data: no functions, structs, inline logic, or runtime behavior.

**Important symbols/configuration:**  
- Include guard: `_dcn_3_2_1_OFFSET_HEADER`.
- Register macro pattern:
  - `#define regNAME 0x....`
  - `#define regNAME_BASE_IDX N`
- Visible register groups are organized by generated `// addressBlock:` comments, including:
  - DCCG/display clocking: `regDENTIST_DISPCLK_CNTL`, `regDPSTREAMCLK_CNTL`, `regDPPCLK*_DTO_PARAM`, `regDCCG_*`.
  - DMU/DMCUB control and mailboxes: `regDMCUB_REGION*`, `regDMCUB_INTERRUPT_*`, `regDMCUB_INBOX*`, `regDMCUB_OUTBOX*`, `regDMCUB_SCRATCH*`, `regDMCUB_CNTL`.
  - Display writeback: `regDWB_*`, `regMCIF_WB_*`.
  - VGA/MMHUBBUB and VM: `regVGA_*`, `regMMHUBBUB_*`, `regDCN_VM_*`.
  - Audio/Azalia: `regAZALIA_*`, `regAZF0STREAM*`, `regAZF0ENDPOINT*`.
  - HUBBUB/HUBP/HUBPREQ/HUBPRET/cursor blocks for instance 0 and start of instance 1.
- `BASE_IDX` values visibly vary between `0`, `1`, and `2`; some identical numeric offsets are reused with different base indices or semantic aliases, e.g. VGA indexed/data-style registers.

**Dependencies:**  
This chunk has no `#include`s and depends only on C preprocessor consumers understanding the AMDGPU register-access convention for `reg...` and `BASE_IDX`. It is likely paired with separate bitfield/mask headers, but those are not visible here.

**Integration role:**  
Driver code can include this header to access DCN 3.2.1 hardware registers by stable symbolic names instead of raw offsets. The `addressBlock` comments preserve hardware block grouping, while the `_BASE_IDX` companion macros let register-access helpers resolve the correct base aperture/table entry.

**Risks:**  
- Values are hardware ABI-like constants; changing offsets or base indices can silently break display, clocking, VM, DMCUB mailbox, audio, or writeback programming.
- Duplicate offsets are intentional in indexed/aliased register spaces; automated deduplication would be unsafe.
- The visible file is generated-looking and very large; hand edits risk drift from hardware definitions.
- This chunk ends mid-macro at `regCURSOR0_1_DMDATA`, so the file view is incomplete and cannot confirm final include-guard closure or later register groups.

**Study notes:**  
Read this as a register map, not executable code. The useful structure is the block ordering, repeated instance layout, and `BASE_IDX` pairing. For example, HUBP/HUBPREQ/HUBPRET/cursor instance 0 begins around offsets `0x05e5`-`0x0688`, while instance 1 begins around `0x06c1` and follows the same naming pattern with shifted offsets.
