# Research: sources/bpf-next/drivers/mfd/rz-mtu3.h

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/rz-mtu3.h`
- Purpose: Internal macro library for building MTU3 channel register-offset tables.
- Important symbols/config:
  - `MTU_8BIT_CH_*`, `MTU_16BIT_CH_*`, `MTU_32BIT_CH_*` macros fill designated-index arrays keyed by logical register enums like `RZ_MTU3_TIER`, `RZ_MTU3_TCNT`, etc.
- Dependencies/integration:
  - Consumed directly by `rz-mtu3.c`; depends on enum indices from the public MTU3 header.
- Risks:
  - Pure preprocessor data construction: correctness depends on matching enum values and macro argument order exactly.
- Study notes: These macros encode the register-layout differences between timer channels and keep the C source readable.
