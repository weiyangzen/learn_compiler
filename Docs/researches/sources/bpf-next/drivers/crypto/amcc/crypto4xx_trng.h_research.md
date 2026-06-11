# Research: sources/bpf-next/drivers/crypto/amcc/crypto4xx_trng.h

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amcc/crypto4xx_trng.h`
Purpose: thin feature gate for optional TRNG support. Important symbols: real prototypes are exposed when `CONFIG_HW_RANDOM_PPC4XX` is enabled, otherwise inline no-op stubs keep the core driver buildable. Integration/study notes: this keeps the main probe/remove logic unconditional while pushing configurability into the header.
