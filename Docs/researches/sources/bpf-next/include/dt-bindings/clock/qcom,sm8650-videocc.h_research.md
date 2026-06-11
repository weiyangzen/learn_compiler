# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-videocc.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-videocc.h`
Purpose: SM8650 video clock binding layered on SM8450. Key symbols: adds `VIDEO_CC_MVS{0,1}{,C}_SHIFT_CLK`, `VIDEO_CC_XO_CLK_SRC`, and `VIDEO_CC_XO_CLK_ARES`. Dependencies: `#include "qcom,sm8450-videocc.h"`. Integration: extends an older ABI rather than redefining the whole block. Risks/study: correctness depends on inherited SM8450 numbering staying unchanged; added IDs start after the imported base range.
